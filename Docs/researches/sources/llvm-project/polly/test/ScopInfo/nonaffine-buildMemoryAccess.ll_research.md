# Research: sources/llvm-project/polly/test/ScopInfo/nonaffine-buildMemoryAccess.ll
## Purpose
Validates Polly ScopInfo behavior for signed-remainder expressions in subscripts or parameters, non-affine region representation, zero-extension bounds and overflow assumptions in `@func`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes.

## Important APIs/Data Structures
- Defined IR function(s): `@func(i32 %param0, i32 %param1, ptr %param2)`.
- Important printed statements: `Stmt_while_cond_i__TO__while_end_i`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `while.cond.i`, `exit1.i`, `while.cond.i.backedge`, `while.end.i`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 3 load, 2 store, 0 call, 1 srem, 1 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- Important Polly/opt flags: `-polly-allow-nonaffine-loops`, `-polly-allow-nonaffine`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@func`.
- The checked statement identifiers include `Stmt_while_cond_i__TO__while_end_i`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Signed remainder expressions require conservative affine approximations; changing them can alter domains or access relations.
- Zero-extension width assumptions can introduce overflow-sensitive invalid contexts.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-allow-nonaffine-loops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 2 FileCheck directive lines. Representative expectations: `Domain :=`; `{ Stmt_while_cond_i__TO__while_end_i[] };`.
