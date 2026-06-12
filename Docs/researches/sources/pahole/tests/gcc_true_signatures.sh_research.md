# Research: sources/pahole/tests/gcc_true_signatures.sh

## Purpose
`gcc_true_signatures.sh` validates the BTF `true_signature` feature for GCC-optimized functions. It checks that optimized BTF signatures can differ from their original DWARF signatures when the feature is enabled.

## Important APIs/Data Structures
The script generates a temporary C program with `struct t`, `tar()`, static `foo()`, `bar()`, globals, and `main()`. It uses `gcc_true` as the temporary executable base path and compares `btf_optimized`, `btf_cmp`, and `dwarf` prototype strings.

## Control Flow
The script creates a temp directory, requires `gcc`, writes and compiles a `-g -O2` C file, encodes BTF in place with `pahole -J --btf_features=+true_signature`, then queries `pfunct --all --format_path=btf` for optimized `foo.*` variants and `pfunct --all` for DWARF `foo`. It skips if GCC did not produce optimized variants, and fails if normalized BTF and DWARF signatures are identical.

## Dependencies
It depends on Bash, GCC, `pahole`, `pfunct`, `objcopy` via `LLVM_OBJCOPY=objcopy`, `grep`, and `test_lib.sh`.

## Integration Points
This test targets `pahole.c` BTF feature parsing and encoder behavior for `true_signature`, and `pfunct.c` output for optimized function names such as `.constprop` or `.isra`.

## Risks
The `btf_cmp` assignment appears to omit a pipe before `awk`, so it may not transform the optimized name as intended. Optimization decisions vary by GCC version and target, causing legitimate skips. In-place `pahole -J` mutates the test executable by adding BTF.

## Test/Build Signals
Pass means BTF encoding succeeded, an optimized `foo.*` function was present in BTF, and its normalized signature differed from DWARF. Skip means GCC is unavailable or no relevant optimization happened.
