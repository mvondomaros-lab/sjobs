# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`sjobs` is a small Click CLI that shows Slurm jobs grouped into RUNNING, PENDING and OTHER tables, under a summary with the user's fair share. It runs one shell script (`sshare`, `sprio`, then `squeue --json`) either locally or on a configured SSH host, and shows the result in an interactive Textual app that refreshes itself (there is no print-once mode). Runtime dependencies are `click`, `rich` and `textual`; see `pyproject.toml` for the supported Python range.

## Commands

- Lint/format: `pixi run lint` (ruff check plus format check), `pixi run format` to apply
- Tests: `pixi run test`, or `python -m unittest discover -s tests -v` in any environment with the package installed (`pip install -e .`)
- Single test: `python -m unittest tests.test_sjobs.JobTests.test_state_flags_override_base_state -v`
- CLI: `sjobs`, `sjobs --all`, `sjobs --user NAME`, `sjobs -H HOST`, `sjobs -c cwd,nodes`, `sjobs --interval 120`, `python -m sjobs`
- Build, as CI does it: `pixi install && pixi build && pixi run hatch build` (conda package plus wheel/sdist)

## Architecture

All Slurm and formatting logic lives in `sjobs/sjobs.py`; `sjobs/tui.py` is the interactive app and only calls into it. `__init__.py` re-exports `main` (the `sjobs` console script), and `__main__.py` enables `python -m sjobs`.

`main` runs a single pipeline:
1. **Config**:
   - `load_config` reads optional TOML from `config_path()`: `SJOBS_CONFIG`, else `$XDG_CONFIG_HOME/sjobs/config.toml`, else `~/.config/sjobs/config.toml`.
   - `resolve_host` picks `--host`, then `SJOBS_HOST`, then `host` from config.
   - `path_prefixes` combines the home directory where `squeue` runs with `path_prefixes` from config.
   - `columns` (keys of `OPTIONAL_COLUMNS`; also `--columns`), `gpu_types` (extra GPU model names), `theme` (TUI, default `auto`) `layout` (`LAYOUTS`: auto/stacked/tabs) and the opt-ins `history_hours` (0–720) and `idle_nodes` are validated.
2. **Command**: `build_script` writes one `sh` script, and `build_cmdline` runs it with `sh -c` locally, or as `ssh HOST "sh -lc '<script>'"` when a host is set. With no host and no local `squeue`, it raises an error naming the three ways to set a host. The script:
   - prints `SJOBS_HOME=` marker lines for `$HOME` and its physical path (Slurm records physical working directories);
   - runs `sshare`, `sprio` (and `sinfo` with `idle_nodes`) through `optional_section`. Each prints a `SJOBS_SECTION=<name>` marker, merges stderr into stdout, and prints `<tool> not found` when the tool is missing, so these steps can never fail the run;
   - prints `SJOBS_SECTION=squeue` and runs `build_squeue_args` last, so squeue's exit status and stderr decide success. `--me` is the default and `--user` takes precedence over `--all`. sshare/sprio get `-u NAME` or `-u "$(id -un)"`, and `--all` leaves sprio unfiltered.
   - User input must stay a single shell-quoted argument. One test checks for injection, and another runs the script in a real `sh` with fake `squeue`/`sshare`/`sprio`.
3. **Fetch**: `run_squeue` runs the command with a timeout. Every failure becomes a `click.ClickException`, so no partial tables are printed. This covers non-zero exit, a missing executable, timeouts, bad JSON, Slurm `errors` and unexpected shapes.
   - `split_sections` returns the homes, the tool sections and the squeue JSON. It drops login-profile noise before the first marker, and treats output without markers as plain JSON.
   - `fetch_snapshot` returns `{jobs, shares, problems}`. `parse_sshare`/`parse_sprio` never raise: unusable output becomes a one-line `problem`, which `render_notes` shows as a faint note. It also runs `resolve_dependencies`, which rewrites a Dependency reason to name the jobs waited for (`after md run succeeds (ends today 18:13)`).
4. **Normalize**: `parse_squeue_json` validates the payload, and `normalize_job(job, prefixes, now, priorities)` turns each raw job into flat display strings.
   - Slurm wraps scalars as `{set, infinite, number}`, so read values through `unwrap_slurm_value`/`format_value`/`epoch`/`time_limit_seconds`.
   - `SLURM_NO_VAL` marks unset array/het IDs and timestamps.
   - GPUs (`format_gpu_requests`): use the allocation in `tres_alloc_str` (typed via `gres_detail` if it only has a generic count) when present, else the scoped `tres_per_{job,node,socket,task}` requests, else `tres_req_str`. An untyped count takes its models from the job's constraint (`features`, e.g. `a100|a40&ssd_2tb`) through `gpu_types_from_features`/`GPU_MODEL_RE`.
   - Pending reasons become words plus a severity through `describe_reason` (`PENDING_REASONS`, QOS/Assoc limit names, `describe_dependency`); `_routine` marks `ROUTINE_REASONS` (shown faint) and `_hint` says what to do (`REASON_HINTS`). Finished states go through `FINISHED_STATES`; `outcome_text` merges state and exit code, `explain_outcome` gives the short `note` and the `_hint`. `_severity` ("error"/"warn"/"ok") drives highlighting and `attention_lines`.
   - `mem` comes from `tres_alloc_str`, else `tres_req_str`; `exit` from `exit_code`. `resources` is the compact `16c 16G A100·80GB` (`format_resources`, `compact_gpus`). `progress` is the bar plus the time left; it, `end_time` and elapsed only exist for jobs still on a node.
   - `_raw` keeps the original job dict for the TUI detail and log views.
   - Times are relative to `now`, which is passed in (tests use a fixed `NOW`): clock times for "when" (`format_when`: `end_time`, `ended`, `est_start` as `~today 21:00`), durations for "how long" (`format_duration`, `<1m` under a minute), plus `format_age`, `format_until`, `progress_bar`.
   - Priority comes from sprio's best partition row, else squeue's `priority`. `format_factors` shows the weighted factors as shares.
5. **Render helpers** (Rich `Text`, used by the app): `render_header`, `render_status`, `attention_lines` (one line per kind: near the time limit, never starts, failed in the last hour), `render_notes`, `category_title` (a section rule with notes on the right, cut to fit one line), `fairshare_note`, `job_cell` (styled cells, the bar in colored segments, the Name cell from `title_parts`).
   - Styles are names in `STYLES` resolved by `resolve_style`, built from ANSI color names so the app maps them to the terminal's palette. The app replaces `muted` with a gray blended from the theme (`muted_color`), as `dim` is too faint on light themes such as Ayu Light. Text is never yellow or cyan; those only color glyphs and bars.
   - `classify_job` buckets jobs by `primary_state`. Flags in `STATE_FLAGS` override the base state, as squeue does.
   - `CATEGORIES` holds each category's title, columns and sort keys. `sort_jobs` sorts by the `_`-prefixed raw keys from `normalize_job` (unset values last; `_priority` is negated so the highest comes first).
   - `category_fields` drops `OPTIONAL_COLUMNS` not in `columns`; `shown_fields` drops columns empty in every row (except `ALWAYS_SHOWN`).
   - `fit_widths` gives each column its natural width, with `CAPPED` columns cut by `cell` (`CUT`: paths keep their end, job IDs their closing bracket, the rest their start). `fit_columns` then fits the window: shrink `SHRINK_TO` columns, drop `DROP_ORDER` columns (least useful first), and only then scroll sideways (thin scrollbars, `ThinScrollBarRender`). Styles come from `cell_style`.
   - To add a column, add a key in `normalize_job`, reference it in `CATEGORIES`, and give it a `DROP_ORDER` rank unless it must always stay.
   - Rows: `category_rows` sorts, then `group_tasks` keeps every row of one array (`_array_job`) together and folds its tasks (`_array_id`) into a `▸` row with `_tasks`, unless the array is in `expanded` (`▾`); `array_summaries` adds `2/4 done`. With all users, `group_users` makes one `▸` row per user (`_group`, `_members`), members indented (`_indent`). `disambiguate` sets `_where` (path tail) for repeated names. `status_glyph` sets `glyph`/`_glyph_style`. `output_path` fills in Slurm filename patterns (`_output`, `_errors`).
   - Changes: `job_changes` compares two snapshots (started/ended), `describe_change` words them; the app makes no in-app popups for them, only OSC 9 with `desktop_notifications`. `x` hides the finished jobs shown (`cleared`, also kept out of `history`).
6. **App** (`tui.py`): `main` checks for a terminal and calls `run_tui` (`SjobsApp`): a header (`#where`, `#status` ticking every second, `#attention`), one `DataTable` per category under a section rule (stacked tables line up their common leading columns through `align_widths`; tabs via `Tabs` when they do not fit, with hysteresis, or as `layout`/`t` says; keys 1–3 switch), `SectionRule` draws `category_title` for its width at paint time, so rules never wrap after a resize; `JobTable` moves the cursor on into the next stacked table at either end. A thread worker calls `fetch_snapshot` every `--interval` seconds (`MIN_INTERVAL` is 30; manual `r` is limited by `MIN_MANUAL_REFRESH`). A failed refresh keeps the last tables; a result for another scope (mine/all before a switch) is dropped, and the first one after a switch is not compared with the last.
   - `remember_finished` keeps jobs that leave squeue in `history` (finished as last seen, running ones as "ended"), shown in Finished until quit; cleared on `a`. Rows of jobs that just started or ended are bold for `CHANGED_SECONDS`.
   - Details: `detail_sections` orders fields by situation (Now / Waiting / Outcome first). They show in one pane (`#preview`), off until Enter (`set_preview`); Enter again or Esc (`action_escape`, before clearing the filter) hides it. `preview_place` puts it beside the tables (`side`, from `PREVIEW_MIN_WIDTH`), below them (`below`, `#main.below`) or over them (`over`, under `PREVIEW_MIN_HEIGHT` rows; the tables keep the focus). A user's row shows their totals. There is no details window; Space expands/folds arrays and users. Fair share sits in the header (`render_header` with `shares`) in every view, as sshare reports the viewer (or `--user`); pending jobs carry its meaning in `_fairshare` (`job_fairshare`, matched by user) for their details. `h` runs `run_check` (`stat` of the output file plus `sstat`, one command, on request); results live in `checks` by job key and show in the pane, which `h` opens.
   - The app runs with `mouse=False`, so the terminal's own selection works everywhere. Keys choose columns (`ColumnChooser`), switch mine/all, filter, show a log tail (`run_tail`, on request), copy the job ID (`y`, OSC 52) and cancel through `run_scancel`/`build_scancel_cmdline`, which only accepts IDs matching `CANCELABLE_JOB_ID_RE`. The footer shows only the common keys; `KEYS` lists all for `?`.
   - Theme: before the app starts, `query_terminal_colors` asks for the terminal's foreground, background and 16 colors (OSC 10/11/4, ended by a device-attributes query every terminal answers). `AYU_THEMES` are registered for Ctrl+P and the config. `terminal_themes` turns them into a Textual `Theme` (`terminal`) and a Rich ANSI palette; without an answer the app uses `textual-light`/`textual-dark`. The focused table's cursor row is a tint of `$primary`; `cursor_foreground_priority="renderable"` keeps cell colors under the cursor.

Each refresh starts exactly one process or SSH connection, which makes exactly one `squeue` call, to keep load on shared Slurm controllers low. A test asserts this. Everything else is on request (`l` tail, `h` check, `c` scancel) or opt-in: `idle_nodes` adds `sinfo` inside the refresh script (`parse_sinfo`, `describe_idle` into `_idle` for jobs waiting their turn, shown in their details), and `history_hours` runs `fetch_history` (one `sacct`, `parse_sacct` into squeue-like dicts for `normalize_job`) at startup and after switching back from all users, never for all users.

## Tests

`tests/test_sjobs.py` and `tests/test_tui.py` (Textual Pilot, `IsolatedAsyncioTestCase`) run fully offline:
- `subprocess.run` and `shutil.which` are patched.
- `setUpModule` points `SJOBS_CONFIG` at a missing file and clears `SJOBS_HOST`, so the developer's own config never leaks in.
- `tests/fixtures/squeue.json`, `sshare.txt` and `sprio.txt` are synthetic fixtures modeled on Slurm 23.11 output. `script_output()` combines them into what the script prints.

## CI

- `.github/workflows/test.yml` runs on pull requests and is reused by the deploy workflow. A lint job runs `pixi run lint`; the test job runs the tests on the oldest and newest supported Python, then checks `sjobs --help` and `python -m sjobs --help`.
- `.github/workflows/deploy.yml` runs on pushes to `main` and on `v*` tags: test, then build.
  - Branch pushes only do a dry run.
  - A `v*` tag must match `version` in `pyproject.toml`. It pushes the artifacts to the `mvondomaros-lab/mvondomaros-lab.github.io` pages repo and opens a PR there.
