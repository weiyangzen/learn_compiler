# Research: sources/llvm-project/polly/test/ScopInfo/invalidate_iterator_during_MA_removal.ll
## Purpose
guards against iterator invalidation while ScopInfo removes memory accesses. The file comments add: Check that no invalidated iterator is accessed while elements from
Additional source notes captured from the test comments:
- the list of MemoryAccesses are removed.
- No CHECK-line because the with no MemoryAccesses left,
- we cannot model a SCoP.

## Important APIs/Data Structures
- IR entry points: `@vorbis_synthesis_blockin(ptr nocapture %v, ptr %A)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: conditional branches, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 3 loads, 1 stores, 0 calls, 0 phi nodes, and 3 branches.

## Control Flow
The function-level CFG uses labels `entry`, `entry.split`, `if.end`, `cleanup`. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- The main risk is analysis drift: SCoP domains, access relations, or printed statement names can change without changing the IR semantics.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
