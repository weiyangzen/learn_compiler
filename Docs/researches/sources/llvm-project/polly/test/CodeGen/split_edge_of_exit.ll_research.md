# Research: sources/llvm-project/polly/test/CodeGen/split_edge_of_exit.ll

## Purpose
`split_edge_of_exit.ll` is a Polly CodeGen LLVM IR regression test for edge splitting around generated SCoP entry and exit blocks. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly '-passes=polly<no-default-opts>' -verify-region-info -disable-output < %s`. Source comments describe: This is a scop directly precedented by a region, i.e. the scop's entry is the region's exit block. This test is to ensure that the RegionInfo is correctly preserved. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `f1`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`, `%N`.
- Important IR constructs: `PHI nodes`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `memory fences`.
- Memory/scalar references observed in loads, stores, or GEPs: `%scevgep2`, `%A`.
- Polly-facing pass/options surface: passes `polly-custom<detect>`, `polly<no-default-opts>` with options/tools `-polly-print-detect`, `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: Edge splitting is central because Polly inserts generated regions on CFG edges and must keep dominance and PHI incoming blocks consistent.

## Control Flow
The block graph begins at `entry` and visits `region1`, `region2`, `return`. Key branches route condition `%exitcond1` to `%region2` or `%region1`; condition `%exitcond2` to `%return` or `%region2`. PHI-carried values such as `%indvar1`, `%indvar2` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `Valid Region for Scop: region2 => return`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly '-passes=polly<no-default-opts>' -verify-region-info -disable-output < %s`, and require the expected exit status plus FileCheck match.
- The file contains 2 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 4 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
