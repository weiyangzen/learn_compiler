# Research: sources/llvm-project/polly/test/ScopInfo/multiple-types-access-offset-not-dividable-by-element-size.ll
## Purpose
Validates Polly ScopInfo behavior for mixed element-type memory accesses in `@multiple_types`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: // For the following accesses the offset expression from the base pointer // is not always a multiple of the type size. void multiple_types(char *Short, char *Float, char *Double) {

## Important APIs/Data Structures
- Defined IR function(s): `@multiple_types(ptr %Short, ptr %Float, ptr %Double)`.
- Important printed memory objects: `MemRef_Short`, `MemRef_Float`, `MemRef_Double`.
- Important printed statements: `Stmt_bb2`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb17`, `bb19`.
- Instruction mix relevant to ScopInfo: 1 phi, 6 getelementptr, 3 load, 3 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=	[Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-polly-allow-differing-element-types`, `-pass-remarks-analysis=polly-scops`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@multiple_types`.
- The printed memory model exposes `MemRef_Short`, `MemRef_Float`, `MemRef_Double` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb2`, tying CFG blocks to Polly schedule domains.

## Risks
- Element-size normalization may regress when offsets are not divisible by the accessed type size or when non-power-of-two widths are used.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -pass-remarks-analysis=polly-scops -polly-allow-differing-element-types -disable-output < %s 2>&1 | FileCheck %s`.
- There are 29 FileCheck directive lines. Representative expectations: `Arrays {`; `i8 MemRef_Short[*]; // Element size 1`; `i8 MemRef_Float[*]; // Element size 1`; `i8 MemRef_Double[*]; // Element size 1`; `}`; `Arrays (Bounds as pw_affs) {`.
