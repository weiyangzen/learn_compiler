# Research: sources/llvm-project/polly/test/CodeGen/read-only-scalars.ll

## Purpose
`read-only-scalars.ll` is a Polly CodeGen LLVM IR regression test for read-only scalar dependences that should remain available after SCoP code generation. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -polly-analyze-read-only-scalars=false '-passes=polly<no-default-opts>' -S < %s | FileCheck %s; opt %loadNPMPolly -polly-analyze-read-only-scalars=true '-passes=polly<no-default-opts>' -S < %s | FileCheck %s -check-prefix=SCALAR`. Source comments describe: SCALAR-LABEL: entry: SCALAR-NEXT: %scalar.s2a = alloca float SCALAR-LABEL: polly.start: The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `foo`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`, `%scalar`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `conditional/unconditional branches`, `integer comparisons`, `floating-point adds`, `integer adds`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%scalar.s2a`, `%A`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `-polly-analyze-read-only-scalars=false`, `%loadNPMPolly`, `-polly-analyze-read-only-scalars=true`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `loop`, `stmt1`, `loop.backedge`, `exit`. Loop/region-shaped labels include `loop`, `loop.backedge`, `exit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%cond` to `%loop` or `%exit`. PHI-carried values such as `%indvar` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK-NOT` prefixes and samples expected output such as `alloca`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -polly-analyze-read-only-scalars=false '-passes=polly<no-default-opts>' -S < %s | FileCheck %s; opt %loadNPMPolly -polly-analyze-read-only-scalars=true '-passes=polly<no-default-opts>' -S < %s | FileCheck %s -check-prefix=SCALAR`, and require the expected exit status plus FileCheck match.
- The file contains 2 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 5 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
