# Research: sources/llvm-project/polly/test/ScopInfo/condtion-after-error-block.ll

## Purpose
Allows uniform branch conditions when all but one incoming block comes from an error condition. Local source comments/context: Verify that we allow scops containing uniform branch conditions, where all but one incoming block comes from an error condition.

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr %X, i64 %p) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: store=3, br=11, phi=4, icmp=3, call=2.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
Similar to the `condition-after-error-block` variant, but the PHI/branch condition is used uniformly for terminator control. Important labels include `entry`, `br`, `br2`, `loop`, `cond`, `cond2`, `merge`, `A`, `B`, `exit`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Rejecting all error-block-referenced PHIs would lose legal SCoPs; accepting non-uniform uses would be unsound. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks statements `Stmt_A` and `Stmt_B`, domains over `p`, and stores to `MemRef_X[0]`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
