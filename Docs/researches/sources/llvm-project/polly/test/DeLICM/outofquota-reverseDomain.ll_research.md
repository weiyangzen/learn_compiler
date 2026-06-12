# Research: sources/llvm-project/polly/test/DeLICM/outofquota-reverseDomain.ll

## Purpose
`outofquota-reverseDomain.ll` is a Polly DeLICM LLVM IR regression test for DeLICM quota exhaustion handling. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -polly-delicm-max-ops=1000000 '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck %s`. Source comments describe: This causes an assertion to fail on out-of-quota after 1000000 operations. (The error was specific to -polly-delicm-max-ops=1000000 and changes in the implementation are likely to change the number of operations The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `test`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%size`, `%lhs`, `%lhsStride`, `%_rhs`, `%res`, `%alpha`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `select expressions`, `integer comparisons`, `floating-point adds`, `integer adds`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx46`, `%arrayidx67`, `%arrayidx75`, `%arrayidx78`, `%resIt.0454`, `%arrayidx185`, `%arrayidx189`, `%arrayidx192`, `%arrayidx200`, `%arrayidx202`, `%arrayidx205`, `%lhs`, plus 3 more.
- Polly-facing pass/options surface: passes `polly-custom<delicm>` with options/tools `-polly-delicm-max-ops=1000000`, `-polly-print-delicm`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `if.end`, `for.cond177.preheader`, `for.body40`, `for.body122.preheader`, `for.body122`, `for.cond.cleanup142.loopexit`, `for.cond.cleanup142`, `for.cond.cleanup179`. Loop/region-shaped labels include `for.cond177.preheader`, `for.body40`, `for.body122.preheader`, `for.body122`, `for.cond.cleanup142.loopexit`, `for.cond.cleanup142`, `for.cond.cleanup179`, `for.body180`, plus 3 more, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%cmp38463` to `%for.body40` or `%for.cond177.preheader`; condition `%cmp120448` to `%for.body122.preheader` or `%for.cond.cleanup142`; condition `%exitcond469` to `%for.cond.cleanup142.loopexit` or `%for.body122`. PHI-carried values such as `%j.0464`, `%i118.0455`, `%resIt.0454`, `%ptmp2.0450`, `%tmp5`, `%tmp6`, `%ptmp2.0.lcssa`, `%j176.0442`, plus 3 more connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly DeLICM's access analysis: statement domains, scalar writes, PHI writes, compatible overwrites, and mapping legality.

## Integration Points
- The file integrates with `polly/test/DeLICM` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `Zone not computed`.
- `-polly-print-delicm` makes the pass expose before/after access maps that FileCheck uses as the integration contract.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. DeLICM legality is easy to overfit: mapping a scalar to memory may remove a scalar dependence but introduce read/write, write/write, lifetime, or occupancy conflicts.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -polly-delicm-max-ops=1000000 '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 13 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
