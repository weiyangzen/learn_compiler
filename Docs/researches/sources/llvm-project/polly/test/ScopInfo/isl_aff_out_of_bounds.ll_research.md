# Research: sources/llvm-project/polly/test/ScopInfo/isl_aff_out_of_bounds.ll
## Purpose
regresses isl affine expression construction for out-of-range or width-sensitive terms. The file comments add: Used to fail with:
Additional source notes captured from the test comments:
- ../../isl/isl_aff.c:591: position out of bounds

## Important APIs/Data Structures
- IR entry points: `@vorbis_lsp_to_curve(ptr %lsp, i32 %m)`.
- Declared/called helpers: `frexp`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loads, stores, GEP address arithmetic, unreachable/error paths.
- Operation counts in the source IR: 2 loads, 1 stores, 1 calls, 1 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `do.body`, `do.end`, `if.then`, `if.end.single_exit`, `if.end`, `while.end`. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. Error or unreachable-style blocks are intentionally present and must not create bogus dependences or invalid schedules. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using opt.
- Notable options: `-passes=polly-custom<detect>`, `-polly-print-detect`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- isl expression construction is sensitive to integer widths, trip-count signs, and overflow assumptions.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect < %s 2>&1`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
