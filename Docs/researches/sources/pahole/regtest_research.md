# Research: sources/pahole/regtest

## Purpose
`regtest` is a Python 2 regression helper for comparing `pahole` output across before/after runs and across DWARF/CTF formats. It walks a configured debuginfo object tree, generates command output into a configured result tree, and launches diffs for changed files.

## Important APIs/Data Structures
Global configuration includes `regtest_output_dir`, `regtest_obj_dir`, `tools`, `all_formats`, `formats`, `len_debug_dir`, `verbose`, and `use_options`. The `tools` dictionary maps command names to format-specific options. Helper functions include `do_tool()`, `do_tools()`, `diff_dir()`, `diff_file()`, `do_ctf()`, `listdebugs()`, and `main()`.

## Control Flow
`main()` installs signal handlers, parses options with `getopt`, and dispatches to generation, CTF encoding, or diff operations. Generation walks `regtest_obj_dir` with `os.path.walk()`, invokes `pahole -F FORMAT` for `.debug` files, and stores output under `before` or `after`. Diff modes compare before/after DWARF output or after DWARF/CTF output. Marker files named `.no_diffs` avoid repeating directory comparisons that had no differences.

## Dependencies
The script depends on Python 2 syntax and APIs (`print` statements, `file()`, `except ..., err`, `os.path.walk()`), external `diff`, `vim`, and the `pahole` binary. It assumes hard-coded local directories under `/media/tb/...`.

## Integration Points
It is a developer-side regression harness around `pahole`, especially historical DWARF-vs-CTF comparison. It predates the listed modern shell tests and is separate from the build systems in the other files.

## Risks
Hard-coded paths make it non-portable without editing. Python 2 is obsolete on many systems. `os.system()` command construction quotes only some paths and does not propagate failures robustly. Diffing opens `vim`, making it interactive and unsuitable for unattended CI.

## Test/Build Signals
There is no build step. A working run requires a populated debuginfo tree and Python 2. Signals are generated output under the configured `before`/`after` directories and empty or inspected diffs from `regtest -d` or `regtest -c`.
