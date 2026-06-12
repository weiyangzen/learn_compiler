# Research: sources/llvm-project/polly/test/ScopInfo/long-sequence-of-error-blocks-2.ll
## Purpose
regresses SCoP detection through a long sequence of error blocks. The file comments add: The execution context of invalid loads in this test case has at some point become very complex and we should bail.

## Important APIs/Data Structures
- IR entry points: `@hoge(ptr %A)`.
- Declared/called helpers: `widget`, `quux`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: conditional branches, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 15 loads, 10 stores, 4 calls, 0 phi nodes, and 16 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb15`, `bb19`, `bb23`, `bb24`, `bb29`, `bb33`, `bb34`, `bb39`, `bb43`, `bb48`, `bb49`, `bb54`, `bb58`, `... 3 more`. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-detect`, `-polly-print-scops`, `-disable-output`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- This file is partly a scalability guard; seemingly harmless algorithmic changes can reintroduce long compile times.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
