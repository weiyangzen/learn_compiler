# Research: sources/systemtap/python/HelperSDT/__init__.py

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/python/HelperSDT/__init__.py`
- Purpose: Python-side dispatcher that loads breakpoint descriptions, installs `sys.settrace`, matches runtime events, and forwards them into `_HelperSDT.trace_callback()`.
- Important symbols: `_Breakpoint`, `_BreakpointList`, `Dispatcher`, `run()`. Breakpoints are indexed by `(file, function, line)` or `(file, function)` depending on call/return mode; flags decode `0x2` as call and `0x1` as return.
- Dependencies: standard `cmd`, `os.path`, `sys`; relative import behavior differs for Python 2 vs 3; requires `/proc/systemtap/<module>/_stp_python{2,3}_probes`.
- Integration role: this is the user-space runtime loaded around traced Python programs, translating kernel-provided breakpoint metadata into trace-hook decisions and C-extension probe emissions.
- Risks: `run()` executes target source via `exec(compile(open(...).read(), ...))` without explicit file closing; `__main__.__dict__.clear()` is invasive; tracing every line/call/return can be expensive. Error handling is mostly `stderr + sys.exit(1)`.
- Study notes: matching normalizes filenames to absolute paths and trims qualified function names to their final component when breakpoints are registered.
