# Research: sources/llvm-project/polly/test/ScopInfo/memcpy-raw-source.ll
## Purpose
checks memcpy modeling when the source is a raw pointer expression. The file comments add: Ensure that ScopInfo's alias analysis llvm.memcpy for,
Additional source notes captured from the test comments:
- like the AliasSetTracker, preserves bitcasts.

## Important APIs/Data Structures
- IR entry points: `@setup_tone_curves()`.
- Declared/called helpers: `llvm.memcpy.p0.p0.i64`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, pointer casts, lifetime or memory intrinsics, noalias inputs, readonly/readnone calls.
- Operation counts in the source IR: 1 loads, 1 stores, 2 calls, 3 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond7.preheader`, `for.body36`, `for.end50`, `for.body74`, `for.inc104`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using opt.
- Notable options: `-aa-pipeline=basic-aa,scoped-noalias-aa,tbaa`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.
- Memory intrinsic declarations are part of the observable contract because Polly has to lower them into conservative read/write access relations.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.
- The memory intrinsic model feeds alias analysis, access relation generation, and runtime check construction.

## Risks
- Pointer/integer casts can hide aliasing facts and produce unsound affine memory references if treated as ordinary arithmetic.
- Memory intrinsics need precise element ranges; off-by-one or null-pointer handling changes can affect runtime checks.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -aa-pipeline=basic-aa,scoped-noalias-aa,tbaa '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
