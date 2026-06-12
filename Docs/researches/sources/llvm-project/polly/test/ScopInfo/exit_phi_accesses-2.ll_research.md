# Research: sources/llvm-project/polly/test/ScopInfo/exit_phi_accesses-2.ll

## Purpose
Checks scalar writes for exit PHIs in a loop that returns a value loaded from memory. Local source comments/context: The file is a reduced LLVM IR regression test for Polly ScopInfo.

## Important APIs/Data Structures
- Primary IR entry: `define float @foo(ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: load=1, br=4, phi=5, getelementptr=1, icmp=1.
- Check prefixes present: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
A loop over `body` reads `A`, updates several PHIs, and exits through `after` to `exit`. Important labels include `entry`, `header`, `body`, `after`, `exit`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Exit PHI values must be represented as scalar writes without extra bogus reads. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks function `foo`, `Stmt_body` domain `0 <= i0 <= 100`, and scalar `MustWriteAccess` entries. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
