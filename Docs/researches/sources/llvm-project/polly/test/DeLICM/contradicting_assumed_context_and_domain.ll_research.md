# Research: sources/llvm-project/polly/test/DeLICM/contradicting_assumed_context_and_domain.ll

## Purpose
`contradicting_assumed_context_and_domain.ll` is a Polly DeLICM LLVM IR regression test for DeLICM behavior when assumed context and statement domains contradict. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck %s`. Source comments describe: The domain of bb14 contradicts the SCoP's assumptions. This leads to 'anything goes' inside the statement since it is never executed, including changing a memory write inside to The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `f`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%arg`, `%arg1`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `calls`, `integer comparisons`, `integer adds`, `multiplication`, `stack allocations`, `unreachable terminators`.
- Memory/scalar references observed in loads, stores, or GEPs: `%tmp11`, `%arg`, `%tmp27`, `%tmp17`, `%tmp`.
- Polly-facing pass/options surface: passes `polly-custom<delicm>` with options/tools `-polly-print-delicm`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `bb` and visits `bb2`, `bb4`, `bb5`, `bb10`, `bb13`, `bb14`, `bb23`, `bb24`. Key branches route condition `true` to `%bb5` or `%bb4`; condition `%tmp8` to `%bb13` or `%bb10`; condition `%tmp22` to `%bb23` or `%bb14`. PHI-carried values such as `%tmp3`, `%tmp15`, `%tmp16`, `%tmp25` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly DeLICM's access analysis: statement domains, scalar writes, PHI writes, compatible overwrites, and mapping legality.

## Integration Points
- The file integrates with `polly/test/DeLICM` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`, `[p_0, arg1] -> { Stmt_bb14[i0] -> MemRef_tmp16__phi[] };`, `new: [p_0, arg1] -> { Stmt_bb14[i0] -> MemRef_tmp[o0] : false };`.
- `-polly-print-delicm` makes the pass expose before/after access maps that FileCheck uses as the integration contract.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. DeLICM legality is easy to overfit: mapping a scalar to memory may remove a scalar dependence but introduce read/write, write/write, lifetime, or occupancy conflicts.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 4 CHECK line(s), 1 function definition(s), and 12 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
