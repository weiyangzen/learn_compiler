# Research: sources/llvm-project/polly/test/DeLICM/confused_order.ll

## Purpose
`confused_order.ll` is a Polly DeLICM LLVM IR regression test for DeLICM access-order reasoning in a previously confusing schedule. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -polly-import-jscop-postfix=transformed -disable-output < %s | FileCheck %s; opt %loadNPMPolly '-passes=polly-custom<import-jscop>' -polly-import-jscop-postfix=transformed -disable-output -pass-remarks-missed=polly-delicm < %s 2>&1 | FileCheck %s -check-prefix=REMARKS`. Source comments describe: ForwardOptree changes the SCoP and may already map some accesses. DeLICM must be prepared to encounter implicit reads (isOriginalScalarKind()) that occur at the beginning of the SCoP The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `confused_order`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%C`, `%rows`, `%cols`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `conditional/unconditional branches`, `integer comparisons`.
- Memory/scalar references observed in loads, stores, or GEPs: `%C`.
- Polly-facing pass/options surface: passes `polly-custom<delicm>`, `polly-custom<import-jscop>` with options/tools `-polly-print-delicm`, `-polly-import-jscop-postfix=transformed`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.body7.lr.ph`, `for.end103`, `if.then110`, `for.inc116`. Loop/region-shaped labels include `for.body7.lr.ph`, `for.end103`, `for.inc116`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `undef` to `%for.body7.lr.ph` or `%for.end103`; condition `%or.cond` to `%if.then110` or `%for.inc116`. PHI-carried values such as `%a_dot_b_domain.0.lcssa` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly DeLICM's access analysis: statement domains, scalar writes, PHI writes, compatible overwrites, and mapping legality.

## Integration Points
- The file integrates with `polly/test/DeLICM` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `No modification has been made`.
- `-polly-print-delicm` makes the pass expose before/after access maps that FileCheck uses as the integration contract.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. DeLICM legality is easy to overfit: mapping a scalar to memory may remove a scalar dependence but introduce read/write, write/write, lifetime, or occupancy conflicts.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -polly-import-jscop-postfix=transformed -disable-output < %s | FileCheck %s; opt %loadNPMPolly '-passes=polly-custom<import-jscop>' -polly-import-jscop-postfix=transformed -disable-output -pass-remarks-missed=polly-delicm < %s 2>&1 | FileCheck %s -check-prefix=REMARKS`, and require the expected exit status plus FileCheck match.
- The file contains 2 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 5 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
