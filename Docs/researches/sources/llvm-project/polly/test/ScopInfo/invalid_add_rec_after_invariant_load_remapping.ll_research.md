# Research: sources/llvm-project/polly/test/ScopInfo/invalid_add_rec_after_invariant_load_remapping.ll
## Purpose
regresses add-recurrence invalidation after invariant-load remapping. The file comments add: This crashed at some point as we place %1 and %4 in the same equivalence class
Additional source notes captured from the test comments:
- for invariant loads and when we remap SCEVs to use %4 instead of %1 AddRec SCEVs
- for the for.body.10 loop caused a crash as their operands were not invariant
- in the loop. While we know they are, ScalarEvolution does not. However, we can simply
- rewrite the AddRecs to hoist everything from the "start" out of the AddRec.

## Important APIs/Data Structures
- IR entry points: `@vorbis_book_decodev_set(ptr %book)`.
- Declared/called helpers: `decode_packed_entry_number`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 4 loads, 0 stores, 3 calls, 1 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond.loopexit`, `for.body`, `if.end`, `for.body.10`, `return`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
