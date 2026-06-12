# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_complex_condition.ll
## Purpose
checks invariant-load modeling under a compound branch condition. The file comments add: Verify that we do not invariant load hoist very complex conditions.

## Important APIs/Data Structures
- IR entry points: `@dct_luma(i32 %block_x, i32 %block_y)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_entry_split`, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 7 loads, 0 stores, 0 calls, 1 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `entry.split`, `land.rhs`, `land.end`, `for.cond34.preheader`, `for.cond104.preheader`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-polly-stmt-granularity=bb`, `-S`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`, `-polly-invariant-load-hoisting=true`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -polly-stmt-granularity=bb -S '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_entry_split`
  - `Domain :=`
  - `[block_y, block_x] -> { Stmt_entry_split[] };`
  - `Schedule :=`
  - `[block_y, block_x] -> { Stmt_entry_split[] -> [] };`
  - `... 5 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
