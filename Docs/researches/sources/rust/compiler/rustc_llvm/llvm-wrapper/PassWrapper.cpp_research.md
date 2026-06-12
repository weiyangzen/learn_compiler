# Research: sources/rust/compiler/rustc_llvm/llvm-wrapper/PassWrapper.cpp

## Purpose

`PassWrapper.cpp` exposes Rust-facing C ABI entry points for LLVM target creation, pass pipeline construction, object/assembly emission, IR printing, time tracing, and Rust's custom ThinLTO flow. It fills gaps in LLVM's C API so `rustc_codegen_llvm` can configure LLVM using Rust-owned policy while keeping most direct LLVM C++ interaction in this wrapper crate.

## Important APIs and Data Structures

- Target and option bridges: `LLVMRustCreateTargetMachine`, `LLVMRustSetLLVMOptions`, `LLVMRustSetDataLayoutFromTargetMachine`, `LLVMRustSetModulePICLevel`, `LLVMRustSetModulePIELevel`, and `LLVMRustSetModuleCodeModel`.
- Enum conversion helpers map Rust ABI enums to LLVM types: `LLVMRustCodeModel`, `LLVMRustCodeGenOptLevel`, `LLVMRustPassBuilderOptLevel`, `LLVMRustRelocModel`, `LLVMRustFloatABI`, `LLVMRustCompressionKind`, and `LLVMRustFileType`.
- Pass/output APIs include `LLVMRustOptimize`, `LLVMRustWriteOutputFile`, `LLVMRustAddLibraryInfo`, `LLVMRustPrintModule`, `LLVMRustPrintPasses`, and `LLVMRustRunRestrictionPass`.
- Profiling hooks use `LLVMRustSelfProfileBeforePassCallback`, `LLVMRustSelfProfileAfterPassCallback`, `LLVMSelfProfileInitializeCallbacks`, and LLVM `PassInstrumentationCallbacks`.
- LTO state is held in `LLVMRustThinLTOData` with `ModuleSummaryIndex`, `ModuleMap`, preserved GUIDs, import/export lists, defined summaries, and resolved ODR linkage. `LLVMRustThinLTOModule` is the input descriptor.

## Control Flow

Target-machine creation normalizes the triple, resolves an LLVM target, builds `TargetOptions` from codegen flags, applies Rust-selected ABI, relocation, trap, EH, TLS, section, split DWARF, debug compression, and large-data settings, then returns a wrapped `TargetMachine`.

`LLVMRustOptimize` converts rustc optimization knobs into `PipelineTuningOptions`, configures PGO or sample PGO, registers analysis managers and pass instrumentation, loads optional LLVM plugins, wires sanitizer and coverage passes, chooses a pipeline by optimization stage, runs verification/linting when requested, and can serialize ThinLTO bitcode and summary buffers back into `LLVMRustBuffer` objects.

Output generation opens object/assembly and optional `.dwo` files, asks the target machine to append codegen passes to a legacy pass manager, runs the module, and disposes the pass manager after LLVM no longer needs the stack-owned output streams.

ThinLTO first merges all module summaries in `LLVMRustCreateThinLTOData`, computes dead symbols, import/export lists, prevailing definitions, ODR resolutions, and index internalization/promotion. Per-module preparation then renames, resolves weak symbols, internalizes, imports from lazy bitcode modules, serializes bitcode, parses bitcode for LTO, and computes cache keys.

## Dependencies

The file depends heavily on LLVM C and C++ headers for target registry, pass builder, LTO, bitcode, sanitizer instrumentation, PGO, target library/runtime information, diagnostics, virtual filesystems, time profiler, and IR printing. It includes `LLVMWrapper.h` for Rust ABI types, wrapper conversions, `LLVMRustSetLastError`, `LLVMRustBuffer`, and `RawRustStringOstream`.

## Integration Points

Rust code calls these `extern "C"` functions from the `rustc_codegen_llvm::llvm::ffi` layer. The enum layouts must match Rust-side declarations exactly. ThinLTO entry points are used by rustc's codegen backend across worker threads, while the pass instrumentation callbacks feed rustc self-profiling. Plugin and Enzyme hooks allow external pass-pipeline augmentation.

## Risks

LLVM version conditionals change behavior for optimization levels, runtime library info, plugin headers, PGO constructor signatures, and summary-list access. Enum layout drift between Rust and C++ can silently select wrong LLVM options. ThinLTO state is shared read-only across concurrent module backends, so ownership and lifetime assumptions around `MemoryBufferRef` and `ModuleMap` are critical. Error paths often store only `LastError`, and some LLVM failures still call `report_fatal_error`. Output stream lifetimes are fragile because LLVM stores stream pointers in generated passes.

## Test and Build Signals

Useful signals include building `rustc_llvm` against all supported LLVM versions and component sets, compiling crates with object and assembly output, running optimized and unoptimized codegen, enabling sanitizers, PGO, coverage, self-profiling, `-Zprint-llvm-passes`, plugin passes, and ThinLTO cache reuse. Failures often appear as backend crashes, verifier errors, missing symbols after LTO, wrong target feature behavior, or malformed object/debug outputs.
