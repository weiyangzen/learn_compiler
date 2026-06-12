# Research: sources/llvm-project/polly/test/DeLICM/load-in-cond-inf-loop.ll

## Purpose
`load-in-cond-inf-loop.ll` is a Polly DeLICM LLVM IR regression test for DeLICM modeling of loads in conditional infinite-loop-like control flow. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck %s`. Source comments describe: When %b is 0, %for.body13 is an infinite loop. In this case the loaded value %1 is not used anywhere. This is a problem when DeLICM tries to map %1 to %arrayidx16 because The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `func`.
- External declarations/intrinsics: none found.
- Global objects: `arr_18`.
- Function parameters and symbolic inputs: `%b`, `%c`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx`, `%arrayidx16`, `%c`, `@arr_18`.
- Polly-facing pass/options surface: passes `polly-custom<delicm>` with options/tools `-polly-print-delicm`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.cond3.preheader`, `for.cond8.preheader`, `for.cond.cleanup6`, `for.cond.cleanup12`, `for.body13`, `for.cond.cleanup`. Loop/region-shaped labels include `for.cond3.preheader`, `for.cond8.preheader`, `for.cond.cleanup6`, `for.cond.cleanup12`, `for.body13`, `for.cond.cleanup`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%cmp` to `%for.cond3.preheader` or `%for.cond.cleanup`; condition `false` to `%for.cond8.preheader` or `%for.cond.cleanup6`; condition `%tobool19.not` to `%for.body13` or `%for.cond.cleanup12`. PHI-carried values such as `%d.039` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly DeLICM's access analysis: statement domains, scalar writes, PHI writes, compatible overwrites, and mapping legality.

## Integration Points
- The file integrates with `polly/test/DeLICM` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `Statistics {`, `After accesses {`, `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`, `[b] -> { Stmt_for_body13[i0, i1, i2] -> MemRef_c[b] };`, `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`, plus 7 more.
- `-polly-print-delicm` makes the pass expose before/after access maps that FileCheck uses as the integration contract.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. DeLICM legality is easy to overfit: mapping a scalar to memory may remove a scalar dependence but introduce read/write, write/write, lifetime, or occupancy conflicts.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 17 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
