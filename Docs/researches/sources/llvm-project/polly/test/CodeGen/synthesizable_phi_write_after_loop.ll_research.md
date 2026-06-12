# Research: sources/llvm-project/polly/test/CodeGen/synthesizable_phi_write_after_loop.ll

## Purpose
`synthesizable_phi_write_after_loop.ll` is a Polly CodeGen LLVM IR regression test for Polly regression behavior captured by this LLVM IR test. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: Check for the correct written value of a scalar phi write whose value is defined within the loop, but its effective value is its last definition when leaving the loop (in this test it is the value 2 for %i.inc). This can be The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `func`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `stores`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%phi.phiops`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `start`, `loop`, `next`, `join`, `return`. Loop/region-shaped labels include `loop`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `true` to `%loop` or `%join`; condition `%cond` to `%loop` or `%next`. PHI-carried values such as `%i`, `%phi` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `polly.stmt.next:`, `store i32 2, ptr %phi.phiops`, `br label %polly.stmt.join`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 3 CHECK line(s), 1 function definition(s), and 6 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
