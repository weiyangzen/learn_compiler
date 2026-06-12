# Research: sources/llvm-project/polly/test/CodeGen/whole-scop-non-affine-subregion.ll

## Purpose
`whole-scop-non-affine-subregion.ll` is a Polly CodeGen LLVM IR regression test for region-based SCoP entry, exit, and partial-write code generation. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: int /* pure */ g() void f(int *A) { if (g()) The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `f`.
- External declarations/intrinsics: `g`.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`.
- Important IR constructs: `loads`, `stores`, `conditional/unconditional branches`, `calls`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%A`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: Region entry and exit structure is central: the generated SCoP may have non-trivial internal blocks or multiple exits that must still reconnect correctly.

## Control Flow
The block graph begins at `entry` and visits `entry.split`, `if.then`, `if.else`, `if.end`. Key branches route condition `%cmp` to `%if.then` or `%if.else`.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as `g`.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `polly.start`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 5 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
