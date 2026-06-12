# Research: sources/llvm-project/polly/test/ScopInfo/constant-non-integer-branch-condition.ll

## Purpose
Regression for constant branch conditions that are not integer constants. Local source comments/context: At some point this caused a problem in the domain generation as we assumed any constant branch condition to be valid. However, only constant integers are interesting and can be handled. Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Primary IR entry: `define i32 @main(ptr %A) #0 {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: store=1, br=3.
- Check prefixes present: `CHECK`.

## Control Flow
Function `main` has a branch-like constant condition shape and a store in the cleanup path. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Domain generation once assumed every constant branch condition was a usable integer condition. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks that statement `Stmt_entry_split__TO__cleanup` is printed. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
