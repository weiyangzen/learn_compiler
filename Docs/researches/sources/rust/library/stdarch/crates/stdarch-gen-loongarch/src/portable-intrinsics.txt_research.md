# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/src/portable-intrinsics.txt

## Purpose

This text file lists LSX and LASX intrinsic names that should be treated as portable implementations by the LoongArch generator instead of having direct LLVM intrinsic bindings generated.

## Important APIs/Data Structures

The file is plain line-oriented data. Non-empty, non-comment lines are intrinsic identifiers such as `lsx_vsll_b` or `lasx_xvadd_w`. Comment lines beginning with `#` divide the list into LSX and LASX groups.

## Control Flow

There is no executable control flow in the file itself. `main.rs` loads it through `include_str!`, trims lines, filters empty lines and comments, and collects the remaining names into a `HashSet`. During `gen_spec()`, matching intrinsic names cause an `impl = portable` line to be emitted in the generated spec.

## Dependencies

The file depends on the naming convention used by LoongArch vendor declarations and generated specs: entries must match the generated `name = ...` value exactly, without the leading double underscore from C builtin declarations.

## Integration Points

It is consumed only by `stdarch-gen-loongarch/src/main.rs`. The downstream integration point is `gen_bind()`, which recognizes `impl = portable` and skips direct wrapper/external-link generation for the following spec entry.

## Risks

Typos or stale names silently fail to match and will cause direct bindings to be generated. Conversely, listing an intrinsic here suppresses direct binding generation, so a missing portable implementation elsewhere would surface later as missing Rust APIs or test failures. The list is duplicated across LSX and LASX naming families, so feature additions need careful updates in both groups where appropriate.

## Test/Build Signals

The most direct signal is generated `.spec` output containing `impl = portable` before each intended intrinsic. A later `core_arch` build can reveal missing portable implementations, while unexpected LLVM link references for names in this list indicate the generator did not match an entry.
