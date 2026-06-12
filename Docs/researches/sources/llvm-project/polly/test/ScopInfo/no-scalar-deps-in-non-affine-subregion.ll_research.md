# Research: sources/llvm-project/polly/test/ScopInfo/no-scalar-deps-in-non-affine-subregion.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Check that we do not generate any scalar dependences regarding x. It is defined and used on the non-affine subregion only, thus we do not need to represent the definition and uses in the model.

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A)`.
- Important printed memory objects: `MemRef_x`.
- Important printed statements: `Stmt_bb2__TO__bb11`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb5`, `bb7`, `bb8`, `bb9`, `bb11`, `bb12`, `bb13`.
- Instruction mix relevant to ScopInfo: 2 phi, 2 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_x` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb2__TO__bb11`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 3 FileCheck directive lines. Representative expectations: `Stmt_bb2__TO__bb11`; `[Scalar: 1]`; `MemRef_x`.
