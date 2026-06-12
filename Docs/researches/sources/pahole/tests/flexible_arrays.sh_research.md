# Research: sources/pahole/tests/flexible_arrays.sh

## Purpose
`flexible_arrays.sh` validates that pahole’s per-struct flexible-array statistics match the member comments emitted in pretty-printed struct layouts.

## Important APIs/Data Structures
The script uses `vmlinux`, `outdir`, temporary source files, and counters for member-level flexible arrays and embedded flexible arrays. It compares grep-derived counts against final stats lines containing `flexible array members:`.

## Control Flow
After resolving vmlinux, it runs `pahole -F btf --sizes --with_embedded_flexible_array` and iterates the struct names. For each struct it captures `pahole STRUCT vmlinux` output, counts comments for direct and embedded flexible arrays, extracts end/middle stats, and records soft failures when counts differ. At the end, any soft failure becomes a test failure.

## Dependencies
It depends on Bash, `pahole`, `grep`, `wc`, `sed`, `cut`, and `test_lib.sh`. It requires vmlinux BTF data with structs containing embedded flexible arrays for meaningful coverage.

## Integration Points
The script exercises `pahole.c` options `--sizes`, `--with_embedded_flexible_array`, and default pretty layout output. It validates `class__has_flexible_array()`, `class__has_embedded_flexible_array()`, and formatting/stat paths indirectly.

## Risks
It invokes `pahole $struct $vmlinux` without `-C`; this relies on `pahole` treating a sole non-file argument as a class name when loading default debug info or interpreting the first argument as class name after load failure. Struct names containing whitespace would break the loop, though C type names generally avoid that. The verbose failure messages include `printf` text passed to `verbose_log`, not actual formatted output.

## Test/Build Signals
Success indicates comment-level flexible-array annotations and summary counters agree for all discovered structs. Failure leaves test data in `outdir` through `test_fail()`.
