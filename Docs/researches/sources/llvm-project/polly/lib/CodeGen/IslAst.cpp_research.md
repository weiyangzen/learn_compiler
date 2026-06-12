# Research: sources/llvm-project/polly/lib/CodeGen/IslAst.cpp

## Purpose

`IslAst.cpp` builds and prints ISL ASTs for Polly SCoPs. It converts a SCoP schedule tree into an `isl_ast_node`, computes the runtime run condition, annotates AST nodes with parallelism and build-context payloads, and exposes `IslAstInfo` queries used by code generation and diagnostics.

The file is the bridge from the polyhedral schedule representation to a structured loop/if/user-node tree that `CodeGeneration.cpp` and ISL node builders can lower to LLVM IR.

## Important APIs and Data Structures

- `IslAst` owns the `Scop`, shared ISL context, AST root, and run condition. `IslAst::create()` and `init()` build the AST.
- `IslAstInfo` wraps `IslAst` and exposes `getAst()`, `getRunCondition()`, `getBuild()`, `getSchedule()`, and parallelism queries for AST nodes.
- `IslAstInfo::IslAstUserPayload` is attached to ISL AST nodes through `isl_id` annotations. Payload fields include build context, parallel flags, innermost/outermost flags, reduction-parallel flags, minimal dependence distance, and broken reductions.
- `AstBuildUserInfo` is temporary state used by ISL build callbacks while entering/leaving for and mark nodes.
- `buildRunCondition()` combines assumed context, invalid context negation, and alias checks into one ISL AST expression.
- `runIslAstGen()` is the exported analysis entry point for building an AST from a `Scop` and dependence-analysis result.

Key options include `polly-parallel`, `polly-ast-print-accesses`, `polly-parallel-force`, `polly-ast-use-context`, `polly-ast-detect-parallel`, and `polly-print-ast`.

## Control Flow

`runIslAstGen()` requests statement-level dependences, checks that the dependence result shares the SCoP ISL context, creates `IslAstInfo`, and optionally prints the AST.

`IslAst::init()` decides whether AST generation is worthwhile using `benefitsFromPolly()`. It configures ISL AST build options, creates an `isl_ast_build` from the SCoP context or full parameter universe, registers an annotation callback for domain nodes, and, if parallel checks are enabled, registers callbacks around for/mark nodes.

Before building the AST root, it computes `RunCondition` from runtime assumptions, invalid contexts, and alias groups. It then calls `isl_ast_build_node_from_schedule()` with the SCoP schedule tree, walks the resulting AST to update statistics, and frees the build object.

For loop nodes, `astBuildBeforeFor()` creates a payload id and runs `astScheduleDimIsParallel()` using dependence information. `astBuildAfterFor()` stores the build context, marks innermost loops, and updates parallel nesting state. SIMD marks are tracked by before/after mark callbacks.

Printing uses custom callbacks. `cbPrintFor()` emits parallel, SIMD, reduction, and minimal-dependence pragmas before printing a for node. `cbPrintUser()` can print modeled memory accesses for each statement when `polly-ast-print-accesses` is enabled.

## Dependencies

This file depends on Polly `CodeGeneration.h`, `DependenceInfo.h`, `ScopDetection.h`, `ScopInfo.h`, options, and `GICHelper`.

ISL dependencies are extensive: AST build, AST node/expression, schedule, set, union map, ids, printer, values, and C/C++ wrapper interop.

LLVM dependencies include command-line options, statistics, debug output, functions, and raw streams.

## Integration Points

`CodeGeneration.cpp` consumes `IslAstInfo::getAst()` and `getRunCondition()` to generate the optimized path and runtime check.

`IslNodeBuilder` uses node payload queries such as `isInnermostParallel()`, `isExecutedInParallel()`, `getBuild()`, and dependence-distance information while lowering loops and user nodes.

Dependence analysis directly affects loop parallelism annotations. Schedule optimization affects the shape of the AST because the root is built from `Scop::getScheduleTree()`.

`Scop` alias groups and assumptions feed `buildRunCondition()`, so modeling decisions from `ScopInfo.cpp` become runtime checks here.

## Risks

The ISL context identity check prevents stale dependence results from being used with a different SCoP. Removing it risks invalid ASTs or use-after-free-like logical errors.

Runtime condition construction is correctness-critical. It must include positive assumptions, exclude invalid contexts, and add sufficient alias checks. Missing a condition can make optimized code run when assumptions are false.

Parallelism detection depends on dependence completeness and reduction handling. Incorrect `IsParallel`, `IsReductionParallel`, or broken-reduction payloads can lead to unsafe parallel code or missed opportunities.

The AST can be skipped when Polly is deemed unprofitable or dependences time out. Downstream code must handle null AST roots, which `CodeGeneration.cpp` does.

The source contains an apparent duplicated call line in `astBuildBeforeFor()` in this snapshot. If this is present in the actual compiled source, it should be checked by building because it may be a transcription or merge artifact.

## Test and Build Signals

This file is in `ISL_CODEGEN_FILES` and compiled into the `Polly` target.

Relevant tests include `-polly-print-ast` output, runtime check printing, alias check generation, `polly-ast-print-accesses`, parallel/SIMD pragma annotation, reduction-parallel loop reporting, and cases where AST/codegen is skipped as unprofitable.

Failure signals include null ASTs where optimization is expected, changed runtime condition expressions, missing or unsafe parallel annotations, ISL assertion/errors during AST build, and downstream codegen mismatches from bad node payloads.
