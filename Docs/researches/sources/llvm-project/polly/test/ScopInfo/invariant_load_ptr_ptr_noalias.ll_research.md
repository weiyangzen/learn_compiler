# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_ptr_ptr_noalias.ll
## Purpose
checks invariant pointer loads under noalias pointer-to-pointer inputs. The file comments add: Note: The order of the invariant accesses is important because A is the
Additional source notes captured from the test comments:
- base pointer of tmp3 and we will generate code in the same order as
- the invariant accesses are listed here.
- void f(int ***A) {
- for (int i = 0; i < 1024; i++)

## Important APIs/Data Structures
- IR entry points: `@f(ptr %A)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements none observed in the file, memory references `MemRef_A`, `MemRef_tmp3`, `MemRef_tmp5`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 3 loads, 1 stores, 0 calls, 1 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb1`, `bb2`, `bb7`, `bb8`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-aa-pipeline=tbaa`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-polly-ignore-aliasing`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, reduction classification is checked, invariant access reporting is checked, array metadata is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -aa-pipeline=tbaa '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -polly-ignore-aliasing -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Invariant Accesses: {`
  - `ReadAccess := [Reduction Type: NONE] [Scalar: 0]`
  - `MemRef_A[42]`
  - `MemRef_tmp3[32]`
  - `}`
  - `Arrays {`
  - `... 4 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
