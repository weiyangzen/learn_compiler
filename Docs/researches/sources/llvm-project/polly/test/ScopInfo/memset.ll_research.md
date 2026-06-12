# Research: sources/llvm-project/polly/test/ScopInfo/memset.ll
## Purpose
checks memory-set modeling as a write access across a region. The file comments add: IR: polly.stmt.for.body3:
Additional source notes captured from the test comments:
- IR:   call void @llvm.memset.p0.i64(ptr align 4 %A, i8 36, i64 187, i1 false)
- #include <string.h>
- void jd(int *A) {
- for (int i = 0; i < 1024; i++)

## Important APIs/Data Structures
- IR entry points: `@jd(ptr noalias %A)`.
- Declared/called helpers: `llvm.memset.p0.i64`.
- Polly-facing structures in checked output: statements `Stmt_for_body3`, memory references `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, lifetime or memory intrinsics, noalias inputs.
- Operation counts in the source IR: 0 loads, 0 stores, 2 calls, 2 phi nodes, and 8 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc4`, `for.end6`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt.
- Notable options: `-polly-allow-differing-element-types`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`, `-S`, `-passes=polly<no-default-opts>`.
- Memory intrinsic declarations are part of the observable contract because Polly has to lower them into conservative read/write access relations.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, must-write accesses are checked, reduction classification is checked, array metadata is checked.
- The memory intrinsic model feeds alias analysis, access relation generation, and runtime check construction.

## Risks
- Memory intrinsics need precise element ranges; off-by-one or null-pointer handling changes can affect runtime checks.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -polly-allow-differing-element-types '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly -S -polly-allow-differing-element-types '-passes=polly<no-default-opts>' < %s 2>&1 | FileCheck --check-prefix=IR %s`
- Representative CHECK expectations:
  - `Arrays {`
  - `i8 MemRef_A[*]; // Element size 1`
  - `}`
  - `Statements {`
  - `Stmt_for_body3`
  - `Domain :=`
  - `... 5 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
