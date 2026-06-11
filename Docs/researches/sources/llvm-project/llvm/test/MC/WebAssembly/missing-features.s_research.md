# Research: sources/llvm-project/llvm/test/MC/WebAssembly/missing-features.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/missing-features.s`
Purpose: verifies missing-feature diagnostics mention the required feature name. Important symbol is `needs_simd`; `i32x4.splat` inside a `v128`-returning function must fail with `instruction requires: simd128`. Risk: depends on exact wording of feature reporting. Study note: this is a feature-gate test, not a typing test.
