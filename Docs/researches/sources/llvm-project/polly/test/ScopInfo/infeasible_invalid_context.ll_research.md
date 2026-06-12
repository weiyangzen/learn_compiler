# Research: sources/llvm-project/polly/test/ScopInfo/infeasible_invalid_context.ll
## Purpose
checks that Polly handles an invalid or infeasible SCoP context without producing unsound domains. The file comments add: DETECT: Valid Region for Scop: if.end116 => for.inc216
Additional source notes captured from the test comments:
- SCOPS-NOT: Statements
- Verify that we detect this scop, but that, due to an infeasible run-time
- check, we refuse to model it.

## Important APIs/Data Structures
- IR entry points: `@readgeo()`.
- Declared/called helpers: `tinsert`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loads, unreachable/error paths.
- Operation counts in the source IR: 1 loads, 0 stores, 2 calls, 4 phi nodes, and 11 branches.

## Control Flow
The function-level CFG uses labels `entry`, `if.end64`, `for.body73`, `if.then93`, `if.else`, `if.then111`, `if.end116`, `if.then120`, `if.else154`, `if.end193`, `for.inc216`, `for.end218`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. Error or unreachable-style blocks are intentionally present and must not create bogus dependences or invalid schedules. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<detect>`, `-polly-print-detect`, `-disable-output`, `-passes=polly-custom<scops>`, `-polly-print-scops`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- An infeasible context or runtime check must remain explicit; simplifying it incorrectly may accept an impossible or invalid SCoP.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=DETECT`
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=SCOPS`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
