# Research: sources/llvm-project/polly/test/CodeGen/scev_looking_through_bitcasts.ll

## Purpose
`scev_looking_through_bitcasts.ll` is a Polly CodeGen LLVM IR regression test for ScalarEvolution expressions and their expansion/reuse by Polly. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: Scalar write of bitcasted value. Instead of writing %b of type %structty, the SCEV expression looks through the bitcast such that SCEVExpander returns %add.ptr81.i of type i8* to be the new value The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `bitmap_set_range`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `stores`, `GEP address calculations`, `conditional/unconditional branches`, `ptrtoint casts`, `bitcasts`, `integer comparisons`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%add.ptr81.i.s2a`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: ScalarEvolution expansion is central: expressions must be materialized in blocks that dominate their uses and remain valid after Polly rewrites the SCoP.

## Control Flow
The block graph begins at `entry` and visits `cond.end32.i`, `cond.true67.i`, `cond.end73.i`, `bitmap_element_allocate.exit`. Loop/region-shaped labels include `cond.end32.i`, `cond.true67.i`, `cond.end73.i`, `bitmap_element_allocate.exit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `false` to `%cond.true67.i` or `%cond.end73.i`.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `polly.stmt.cond.end73.i:`, `store ptr %scevgep, ptr %add.ptr81.i.s2a, align 8`, `br label %polly.exiting`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 4 CHECK line(s), 1 function definition(s), and 5 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
