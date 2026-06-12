# Research: sources/llvm-project/polly/test/ScopInfo/isl_trip_count_03.ll
## Purpose
checks trip-count extraction and isl set construction for loop domains. The file comments add: Test comes from a bug (15771) or better a feature request. It was not allowed
Additional source notes captured from the test comments:
- in Polly in the old domain generation as ScalarEvolution cannot figure out the
- loop bounds. However, the new domain generation will detect the SCoP.

## Important APIs/Data Structures
- IR entry points: `@foo(i32 %n)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_next`, memory references `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 1 loads, 1 stores, 0 calls, 1 phi nodes, and 6 branches.

## Control Flow
The function-level CFG uses labels `entry`, `entry.split`, `for.body.lr.ph`, `for.body`, `for.next`, `for.cond.for.end_crit_edge`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked, SCoP parameter context is checked.

## Risks
- isl expression construction is sensitive to integer widths, trip-count signs, and overflow assumptions.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Context:`
  - `[n] -> {  : -2147483648 <= n <= 2147483647 }`
  - `p0: %n`
  - `Statements {`
  - `Stmt_for_next`
  - `Domain :=`
  - `... 7 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
