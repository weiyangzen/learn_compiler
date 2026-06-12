# Research: sources/llvm-project/polly/test/CodeGen/multiple-scops-in-a-row-disappearing.ll

## Purpose
- checks sequential SCoPs when one may disappear or become unprofitable during generation The local comments add context: optimizing region1 as invalidates region2's SCoP. It is not recognized as a SCoP anymore because of aliasing.

## Important APIs/Data Structures
- Defined API surface: `@testcase` (void return, 10 argument(s)).
- Memory modelling centers on 6 load(s), 3 store(s), 8 getelementptr expression(s).

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `bb`, `region1_entry`, `bb12`, `bb14`, `region1_exit`, `region2_entry`, `bb19`, `bb24`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 9 branch instruction(s), including 7 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-disable-output`, `-passes=polly`, `-polly-debug`.

## Integration Points
- The file integrates with LLVM lit by piping this IR through Polly and matching the generated LLVM IR or diagnostic SCoP dump.

## Risks
- The main risk is semantic drift between the original reduced IR and Polly's generated replacement region.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -passes=polly -disable-output -polly-debug < %s 2>&1 | FileCheck %s`
- FileCheck coverage: 2 check directive line(s).
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
