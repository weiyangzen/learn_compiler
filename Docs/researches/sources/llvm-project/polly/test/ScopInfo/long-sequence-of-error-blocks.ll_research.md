# Research: sources/llvm-project/polly/test/ScopInfo/long-sequence-of-error-blocks.ll
## Purpose
regresses SCoP detection through a long sequence of error blocks. The file comments add: This test case contains a long sequence of branch instructions together with
Additional source notes captured from the test comments:
- function calls that are considered 'error blocks'. We verify that the
- iteration spaces are not overly complicated.

## Important APIs/Data Structures
- IR entry points: `@hoge(ptr %A)`.
- Declared/called helpers: `widget`, `quux`.
- Polly-facing structures in checked output: statements `Stmt_bb15`, `Stmt_bb19`, `Stmt_bb24`, `Stmt_bb29`, memory references `MemRef_A`.
- IR features exercised: conditional branches, loads, stores, GEP address arithmetic, unreachable/error paths.
- Operation counts in the source IR: 7 loads, 4 stores, 2 calls, 0 phi nodes, and 7 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb15`, `bb19`, `bb23`, `bb24`, `bb29`, `bb33`, `bb34`. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. Error or unreachable-style blocks are intentionally present and must not create bogus dependences or invalid schedules. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`, `-polly-invariant-load-hoisting=true`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, must-write accesses are checked, reduction classification is checked, SCoP parameter context is checked, invalid-context handling is checked, assumed context is checked.

## Risks
- This file is partly a scalability guard; seemingly harmless algorithmic changes can reintroduce long compile times.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Assumed Context:`
  - `[tmp17, tmp21, tmp27, tmp31] -> {  :  }`
  - `Invalid Context:`
  - `[tmp17, tmp21, tmp27, tmp31] -> { : (tmp17 < 0 and tmp21 < 0) or (tmp17 < 0 and tmp21 > 0) or (tmp17 > 0 and tmp21 < 0) or (tmp17 > 0 and tmp21 > 0) or (tmp27 = 3 and tmp31 <= 143) }`
  - `Statements {`
  - `Stmt_bb15`
  - `... 19 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
