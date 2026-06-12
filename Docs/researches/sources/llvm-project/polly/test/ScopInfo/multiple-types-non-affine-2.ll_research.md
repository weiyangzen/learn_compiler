# Research: sources/llvm-project/polly/test/ScopInfo/multiple-types-non-affine-2.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation, mixed element-type memory accesses, zero-extension bounds and overflow assumptions in `@multiple_types`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: // Check that accessing one array with different types works, // even though some accesses are non-affine. void multiple_types(char *Short, short *Char, char *Double) {

## Important APIs/Data Structures
- Defined IR function(s): `@multiple_types(ptr noalias %Short, ptr noalias %Char, ptr noalias %Double)`.
- Important printed memory objects: `MemRef_Short`, `MemRef_Char`, `MemRef_Double`.
- Important printed statements: `Stmt_bb2`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb20`, `bb22`.
- Instruction mix relevant to ScopInfo: 1 phi, 6 getelementptr, 3 load, 3 store, 0 call, 0 srem, 2 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=	[Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-polly-allow-differing-element-types`, `-polly-allow-nonaffine`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@multiple_types`.
- The printed memory model exposes `MemRef_Short`, `MemRef_Char`, `MemRef_Double` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb2`, tying CFG blocks to Polly schedule domains.
- A secondary `polly<no-default-opts>` run acts as an integration smoke test for the broader Polly pipeline.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Element-size normalization may regress when offsets are not divisible by the accessed type size or when non-power-of-two widths are used.
- Zero-extension width assumptions can introduce overflow-sensitive invalid contexts.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-allow-differing-element-types '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-nonaffine -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-allow-differing-element-types '-passes=polly<no-default-opts>' -polly-allow-nonaffine -disable-output`.
- There are 24 FileCheck directive lines. Representative expectations: `Arrays {`; `i16 MemRef_Short[*]; // Element size 2`; `i8 MemRef_Char[*]; // Element size 1`; `i32 MemRef_Double[*]; // Element size 4`; `}`; `Statements {`.
