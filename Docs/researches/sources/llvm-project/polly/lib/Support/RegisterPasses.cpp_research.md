# Research: sources/llvm-project/polly/lib/Support/RegisterPasses.cpp

## Purpose

`RegisterPasses.cpp` wires Polly into LLVM's New Pass Manager. It defines command-line options, parses Polly pipeline parameters, builds early and late Polly pipelines, registers textual pipeline callbacks, and exposes `getPollyPluginInfo()` for plugin loading.

## Important APIs and Data Structures

- `PollyCategory` groups Polly command-line options.
- Options control activation, pass position, optimizer choice, code generation mode, vectorization, import/export, DCE, DeLICM, simplify, dumping, and diagnostics.
- `parsePollyOptions`, `parsePollyDefaultOptions`, and `parsePollyCustomOptions` produce `PollyPassOptions`.
- `buildCommonPollyPipeline`, `buildEarlyPollyPipeline`, and `buildLatePollyPipeline` assemble pass managers.
- `parseFunctionPipeline`, `parseModulePipeline`, and `parseCGPipeline` use `PollyPasses.def`.
- `registerPollyPasses(PassBuilder &PB)` registers callbacks and extension points.
- `getPollyPluginInfo()` returns `PassPluginLibraryInfo`.

## Control Flow

Registration starts by associating pass class names with textual names from `PollyPasses.def`, then installs parsing callbacks for function, module, and CGSCC pipelines. Depending on `-polly-position`, Polly is inserted either at pipeline start with canonicalization or at the vectorizer-start extension point. The option parser begins from command-line defaults, applies explicit pass toggles and `stopafter`, implicitly enables required prerequisite phases, applies default/end-to-end presets, then checks consistency.

## Dependencies

The file depends on Polly pass headers for detection, SCoP info, dependences, optimizer, code generation, JSON import/export, DeLICM, forward-op-tree, simplify, pruning, dumping, and inlining. It depends on LLVM `PassBuilder`, pass managers, `PassPlugin`, command-line parsing, verifier/CFG utilities, virtual file systems, and IPO/scalar simplification infrastructure.

## Integration Points

This is the boundary between Polly and LLVM driver pipelines. `PollyFunctionPass` receives the parsed phase configuration. `buildCanonicalicationPassesForNPM` is used for early insertion. Dump passes can materialize IR before and after Polly. `ScopInlinerPass` is registered as a CGSCC pass. The plugin info function is consumed by LLVM's pass plugin loader.

## Risks

The parser enforces phase ordering and no repeated phases, so new phases must be ordered consistently with `PassPhase`. Option interactions are subtle: command-line flags, custom pipeline parameters, default options, and `stopafter` all affect `PollyPassOptions`. Late-position dump-to-file options deliberately fatal-error because module dumping is unavailable there. Passing captured `FS` through callbacks must remain valid for inliner and pass-builder construction.

## Test and Build Signals

Build signals include successful compilation of all macro expansions from `PollyPasses.def`. Runtime signals include `opt -passes=polly`, `opt -passes=polly-custom<...>`, plugin loading, early versus before-vectorizer insertion, dump-before/dump-after behavior, and error diagnostics for invalid parameter names, values, or out-of-order phases.
