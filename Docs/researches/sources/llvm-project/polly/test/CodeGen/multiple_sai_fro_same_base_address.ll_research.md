# Research: sources/llvm-project/polly/test/CodeGen/multiple_sai_fro_same_base_address.ll

## Purpose
- checks multiple scalar array information records that resolve to the same base address The local comments add context: The IR has two ScopArrayInfo for the value %next.0. This used to produce two phi nodes in polly.merge_new_and_old, one illegaly using the result of the other. There must be only one merge phi, no need to generate them for arrays.

## Important APIs/Data Structures
- Defined API surface: `@leval_or` (void return, 0 argument(s)).
- Named IR data structures: `%struct.obj.2.290.322.338.354.482.546.594.626.818.898.914.962`, `%union.anon.1.289.321.337.353.481.545.593.625.817.897.913.961`, `%struct.anon.0.288.320.336.352.480.544.592.624.816.896.912.960`.
- Memory modelling centers on 2 load(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `while.cond`, `if.then`, `cond.end.i28`, `sw.bb1.i30`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-position=before-vectorizer`, `-polly-print-scops`.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- The main risk is semantic drift between the original reduced IR and Polly's generated replacement region.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-position=before-vectorizer '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=SCOP` | `opt %loadNPMPolly -polly-position=before-vectorizer '-passes=polly<no-default-opts>' -S < %s | FileCheck %s --check-prefix=IR`
- FileCheck coverage: 4 check directive line(s) with explicit prefix group(s) `IR`, `SCOP`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
