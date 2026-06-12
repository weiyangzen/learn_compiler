# Research: sources/pahole/ctfdwdiff

## Purpose
`ctfdwdiff` is a Bash regression helper that compares tool output loaded from CTF against output loaded from DWARF. It can run on one object or scan directories of single-CU object files, generating temporary CTF and DWARF textual outputs and diffs.

## Important APIs/Data Structures
- `results_dir=/tmp/ctfdwdiff`.
- Functions: `diff_tool`, `diff_one`, and `diff_dir`.
- Tools invoked: `pahole`, `pfunct`, `readelf`, `diff`, and optionally `vim`.
- Generated files: `$obj.$tool.ctf.c`, `$obj.$tool.dwarf.c`, and `$obj.$tool.diff` under the results directory.

## Control Flow
The script deletes and recreates `/tmp/ctfdwdiff`. With fewer than two arguments, it recursively visits directories from the current tree, considers `*.o` files, skips objects with a compile-unit count other than one, runs `pahole -Z` to add/generate CTF, and then compares `pahole` and `pfunct` CTF-versus-DWARF output. With two or more arguments, it compares a single object. `diff_tool` keeps nonempty diff files and exits, optionally opening them in `vim`; empty diffs cause temporary outputs to be removed.

## Dependencies
The script depends on Bash, `find`, `ls`, `readelf`, `grep`, `wc`, `pahole`, `pfunct`, `diff`, `vim` for optional viewing, and a writable `/tmp`.

## Integration Points
It exercises CTF encoder generation through `pahole -Z`, CTF loader output through `-F ctf`, and DWARF loader output through `-F dwarf`. It also validates both `pahole` type output and `pfunct` function output in relation to `ctf_encoder.c` and `ctf_loader.c`.

## Risks
The script uses unquoted variables and `ls *.o`, so whitespace and unusual filenames are unsafe. It exits `0` when a diff is found, which may not be useful for automated failure detection. Directory traversal changes directories inside a pipeline, which can be hard to debug. The single-CU filter relies on textual `readelf -wi`/`grep DW_TAG_compile_unit` counts.

## Test/Build Signals
No remaining diff files means CTF and DWARF textual outputs matched for all processed objects. A retained `.diff` file under `/tmp/ctfdwdiff` is the main failure signal. Successful runs also require `pahole -Z` to complete for each object.
