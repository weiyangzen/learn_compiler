# Research: sources/llvm-project/polly/test/ScopInfo/loop-multiexit-succ-cond.ll
## Purpose
checks loop domains and successor conditions for loops with multiple exits. The file comments add: The SCoP contains a loop with multiple exit blocks (BBs after leaving
Additional source notes captured from the test comments:
- the loop). The current implementation of deriving their domain derives
- only a common domain for all of the exit blocks. We disabled loops with
- multiple exit blocks until this is fixed.
- Check that we do not crash and generate valid IR.

## Important APIs/Data Structures
- IR entry points: `@func(i64 %count1, i64 %count2, i32 %dobreak, ptr %A)`.
- Declared/called helpers: `g`.
- Polly-facing structures in checked output: statements `Stmt_loop_enter`, `Stmt_loop_break`, `Stmt_loop_finish`, `Stmt_loop_skip`, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, stores, unreachable/error paths.
- Operation counts in the source IR: 0 loads, 5 stores, 3 calls, 10 phi nodes, and 13 branches.

## Control Flow
The function-level CFG uses labels `entry`, `loopguard`, `loop_enter`, `loop_header`, `loop_continue`, `loop_break`, `loop_break_error`, `loop_break_g`, `loop_finish`, `loop_finish_error`, `loop_skip`, `loop_skip_error`, `return`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. Error or unreachable-style blocks are intentionally present and must not create bogus dependences or invalid schedules. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`, `-passes=polly<no-default-opts>`, `-S`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement domains are checked, SCoP parameter context is checked, invalid-context handling is checked, assumed context is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s 2>&1 | FileCheck %s --check-prefix=IR`
- Representative CHECK expectations:
  - `Assumed Context:`
  - `[count1, dobreak, count2] -> {  :  }`
  - `Invalid Context:`
  - `[count1, dobreak, count2] -> {  : (count1 > 0 and dobreak > 0) or count1 <= 0 or (count1 > 0 and dobreak <= 0 and count2 > 0) }`
  - `Stmt_loop_enter`
  - `Domain :=`
  - `... 7 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
