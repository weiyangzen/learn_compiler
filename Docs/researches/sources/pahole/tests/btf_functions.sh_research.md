# Research: sources/pahole/tests/btf_functions.sh

## Purpose
`btf_functions.sh` validates BTF function encoding against DWARF function information. It checks that encoded BTF functions match DWARF prototypes and that functions skipped during BTF encoding are skipped for legitimate reasons.

## Important APIs/Data Structures
The script uses helper functions from `test_lib.sh`, `vmlinux`, `outdir`, generated `skipped_fns`, `dwarf.funcs`, and `btf.funcs` files. It also builds and inspects `tests/bin/test_bin` for corner cases. Counters track exact matches, inline matches, const-insensitive matches, return mismatches, parameter mismatch categories, warnings, and legitimate uncertain-location skips.

## Control Flow
The script resolves a vmlinux file, encodes detached BTF with `pahole --btf_features=default --lang_exclude=rust`, captures verbose skip messages, and compares `pfunct` DWARF prototypes to BTF prototypes. It verifies skipped functions are absent from BTF and checks skip messages for incompatible returns or parameters. It then builds `test_bin`, encodes it, compares prototypes again, and confirms uncertain parameter-location skips involve packed structs.

## Dependencies
It depends on Bash, `pahole`, `pfunct`, `sort`, `uniq`, `awk`, `grep`, `wc`, `sed`, `realpath`, and `make`. It needs a kernel `vmlinux` with usable DWARF/BTF input for the first phase and GCC via the test fixture Makefile for the second phase.

## Integration Points
This test directly exercises `pahole.c` BTF encoder options and `pfunct.c` BTF/DWARF prototype readers. It also uses `tests/bin/Makefile` and `tests/bin/test_bin.c` to make architecture/ABI-specific skip behavior visible.

## Risks
There appears to be a typo: `pfunct --format_path=btf $outdir/test_bin.btd` references `.btd` while the encoded file is `test_bin.btf`; the variable is not subsequently used, but the command can still confuse debugging. Grep-based prototype matching can be sensitive to function names that are substrings of others. The test may be slow and depends on local vmlinux availability.

## Test/Build Signals
Success ends with `test_pass`. Failure signals include mismatched BTF/DWARF prototypes, skipped functions found in BTF, insufficient evidence for skip reasons, failure to build `test_bin`, or missing packed-struct justification for uncertain parameter locations.
