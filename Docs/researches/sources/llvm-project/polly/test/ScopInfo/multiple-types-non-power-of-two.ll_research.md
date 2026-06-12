# Research: sources/llvm-project/polly/test/ScopInfo/multiple-types-non-power-of-two.ll
## Purpose
Validates Polly ScopInfo behavior for mixed element-type memory accesses, zero-extension bounds and overflow assumptions in `@multiple_types`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void multiple_types(i8 *A) { for (long i = 0; i < 100; i++) { A[i] = *(i1 *)&A[1 * i] +

## Important APIs/Data Structures
- Defined IR function(s): `@multiple_types(ptr %A)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_bb2`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb20`, `bb22`.
- Instruction mix relevant to ScopInfo: 1 phi, 12 getelementptr, 99 load, 1 store, 0 call, 0 srem, 1 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-allow-differing-element-types`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@multiple_types`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb2`, tying CFG blocks to Polly schedule domains.

## Risks
- Element-size normalization may regress when offsets are not divisible by the accessed type size or when non-power-of-two widths are used.
- Zero-extension width assumptions can introduce overflow-sensitive invalid contexts.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-differing-element-types -disable-output < %s 2>&1 | FileCheck %s`.
- There are 29 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_bb2`; `Domain :=`; `{ Stmt_bb2[i0] : 0 <= i0 <= 99 };`; `Schedule :=`; `{ Stmt_bb2[i0] -> [i0] };`.
