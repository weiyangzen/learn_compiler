# Research: sources/meson/mesonbuild/mlog.py

## Purpose

`mlog.py` is Meson's central logging facility. It routes messages to console, `meson-log.txt`, setup logs, CI fold output, pagers, and warning counters while handling ANSI decoration, quiet/verbose modes, timestamps, nested output, and fatal warnings.

## Important APIs and Data Structures

- `_Logger` owns mutable logging state: log files, nesting stack, stderr routing, fatal-warning policy, quiet mode, pager process, timestamp origin, and `logged_once` suppression keys.
- Module-level aliases such as `log`, `warning`, `error`, `debug`, `shutdown`, and `nested` expose the singleton `_logger`.
- `_Severity` defines notice, warning, error, and deprecation labels.
- `AnsiDecorator` and `AnsiText` represent colorized or composed text while preserving plain lengths.
- Color helpers (`bold`, `red`, `green`, `yellow`, etc.) produce `AnsiDecorator` instances.
- Utility functions include `get_error_location_string()`, `format_list()`, `code_line()`, `ci_fold_file()`, and `get_relative_path()`.

## Control Flow

`initialize()` opens the log and setup-log files and records fatal-warning behavior. Normal logging runs through `_Logger.log()`, `_should_log()`, and `_log()`: arguments are converted by `process_markup()`, written to log files without ANSI codes, optionally recolored for terminal output, and printed unless quiet mode suppresses non-errors. Severity helpers call `_log_error()`, which prefixes labels, adds source location if available, increments the warning counter, and raises on fatal warnings when configured.

Pager handling starts only when console color is supported and a pager command is found. `shutdown()` closes log files or stops the pager. Context managers temporarily disable stdout, force logging, track nested output prefixes, or isolate warning counts.

## Dependencies

The module mostly uses Python standard libraries (`os`, `sys`, `subprocess`, `shlex`, `time`, `pathlib`, `platform`, `shutil`). Windows ANSI support uses `ctypes`. It imports `MesonException` and `relpath` lazily to avoid heavier top-level dependencies and type-checks Meson parser nodes for location reporting.

## Integration Points

Almost every Meson subsystem imports `mlog` for diagnostics. The module writes files under the configured Meson log directory, emits CI-specific command hints and grouped log sections, and feeds human-readable error locations into exceptions and warnings. External project support uses `ci_fold_file()` to expose hidden logs on CI failures.

## Risks

Logging state is singleton and mutable, so nested contexts or repeated initialization must be paired with shutdown carefully. `logged_once` keys are stringified arguments, which can suppress messages unexpectedly if different objects render identically. Windows color detection mutates stream attributes and depends on console mode APIs. Fatal warnings raise after logging, so callers must expect warning paths to abort. `get_log_dir()` is annotated as non-optional but can be unset if logging is used before initialization.

## Test and Build Signals

Relevant signals include unit tests for ANSI stripping/preservation, quiet mode, `once=True` suppression, fatal warning exceptions, nested prefixes, warning counters, CI fold formatting, and Unicode fallback behavior. End-to-end configure tests should confirm `meson-log.txt` and `meson-setup.txt` are created, flushed, and closed correctly.
