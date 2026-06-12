# Research: sources/pahole/tests/pfunct-btf-decl-tags.sh

## Purpose
`pfunct-btf-decl-tags.sh` verifies that `pfunct` prints BTF declaration tags when reading BTF from an object file.

## Important APIs/Data Structures
The script defines a temporary object path, an inline C source using `__attribute__((btf_decl_tag()))`, an AWK program `sort_tags` to normalize tag order, and an `expected` output block for `foo`, `bar`, and `buz`.

## Control Flow
It creates temp paths, requires `clang`, compiles an inline BPF-target C source with debug info, runs `pfunct -P -F btf` on the object, normalizes/sorts declaration tags, and diffs the result against expected lines. Empty diff passes; otherwise it prints diagnostics and fails.

## Dependencies
It depends on Bash, Clang with BPF target support, `pfunct`, `awk` with `asort()` support, `sort`, `diff`, and `test_lib.sh`.

## Integration Points
This script directly covers `pfunct.c` prototype printing from the BTF loader and the BTF decl-tag support emitted/loaded elsewhere in dwarves.

## Risks
`asort()` is a GNU awk extension, so non-gawk awk implementations can fail. Clang/BPF support availability determines whether the test can run. The test assumes `pfunct` prints decl tags as tokens before the prototype.

## Test/Build Signals
Pass confirms `pfunct -P -F btf` emits `a b c void foo(void);`, `a b void bar(void);`, and `a void buz(void);` after tag-order normalization.
