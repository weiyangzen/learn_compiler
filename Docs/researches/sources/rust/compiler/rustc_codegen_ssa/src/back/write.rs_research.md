# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/write.rs

## Purpose
`write.rs` coordinates the asynchronous backend phase after MIR-to-backend-IR codegen begins. It builds per-module backend configuration, schedules optimization/codegen work across jobserver-controlled worker threads, handles fat and thin LTO, copies incremental artifacts, emits diagnostics from worker threads on the main thread, and produces final per-crate output artifacts.

## Important APIs/Data Structures
- `EmitObj` and `BitcodeSection` describe whether a module emits no object, raw bitcode, or object code with optional embedded bitcode.
- `ModuleConfig` contains optimization, sanitizer, PGO, coverage, output, verification, vectorization, merge-functions, plugin, autodiff, and offload settings for a module.
- `TargetMachineFactoryConfig` and `TargetMachineFactoryFn` configure backend target-machine creation, including split DWARF and output object path.
- `CodegenContext` is the serializable shared context passed to worker threads and backend methods.
- Work scheduling types include `WorkItem`, `ThinLtoWorkItem`, `WorkItemResult`, `FatLtoInput`, `ThinLtoInput`, `ComputedLtoType`, `Message`, `ThinLtoMessage`, `Coordinator`, and `OngoingCodegen`.
- `SharedEmitter` and `SharedEmitterMain` shuttle diagnostics, inline assembly errors, and fatal messages from worker threads to the main thread.

## Control Flow
`start_async_codegen()` creates regular and allocator `ModuleConfig`s, sets up coordinator and diagnostic channels, starts `start_executing_work()` on a coordinator thread, and returns `OngoingCodegen` to the frontend. The frontend waits for `CguMessage`, codegens one CGU, and submits it with `submit_codegened_module_to_llvm()`. Cached post-LTO and pre-LTO modules use the related submit helpers.

The coordinator loop tracks codegen state, main thread state, queued LLVM work, jobserver tokens, and running workers. It keeps enough optimized work queued to avoid starving workers while limiting memory growth. Worker threads run `execute_optimize_work_item()` or `execute_copy_from_cache_work_item()`. Optimized modules either finish with backend codegen, become fat-LTO inputs, or become ThinLTO buffers depending on `compute_per_cgu_lto_type()`.

When all initial work is done, the coordinator returns either final `CompiledModules`, fat-LTO inputs, or ThinLTO inputs. `OngoingCodegen::join()` joins the coordinator, runs deferred fat or thin LTO if needed, checks worker diagnostics, sorts compiled modules deterministically, stores incremental work products, and calls `produce_final_output_artifacts()` to copy requested outputs and remove temporary files.

ThinLTO has a second scheduler in `do_thin_lto()`. It asks the backend to produce ThinLTO modules/copy jobs, sorts work by estimated cost, uses jobserver tokens, spawns `spawn_thin_lto_work()`, and collects `CompiledModule`s.

## Dependencies
- Backend trait methods from `ExtraBackendMethods` and `WriteBackendMethods`.
- LTO support from `back::lto`, including serialized modules and LTO validation.
- Incremental compilation helpers from `rustc_incremental`.
- Jobserver token management from `rustc_data_structures::jobserver`.
- Session output configuration, profiling, diagnostics, target options, and output filenames from rustc session/middle crates.
- Filesystem helpers such as `link_or_copy`, `fs::copy`, `fs::write`, and `ensure_removed`.

## Integration Points
- The frontend codegen driver uses `OngoingCodegen` to synchronize MIR-to-IR production with backend optimization.
- Backends implement the trait methods called here: `optimize`, `codegen`, `serialize_module`, `run_thin_lto`, `optimize_and_codegen_thin`, `optimize_and_codegen_fat_lto`, and target-machine creation.
- The link pipeline consumes `CompiledModules` and temporary artifacts produced here.
- Incremental compilation stores and reloads CGU work products through cache copy helpers.
- LTO symbol preservation depends on `CrateInfo` fields passed into `join()` and on `lto.rs`/`symbol_export.rs`.

## Risks
- The scheduler is concurrency-sensitive: incorrect token accounting, main-thread state transitions, or queue heuristics can deadlock, oversubscribe, or increase memory use.
- Worker fatal errors are transmitted out of band; missed `SharedEmitterMain::check()` calls could delay or hide diagnostics.
- Several file operations panic on expected-internal invariants, such as writing pre-LTO bitcode or missing cached object files.
- Output cleanup rules must stay aligned with rlib creation and user-requested `--emit`/`-C save-temps` behavior to avoid deleting needed artifacts or leaving unwanted temporaries.
- LTO mode decisions must account for linker-plugin LTO and rlib-only outputs; otherwise modules can be codegened too early or not optimized at all.
- Windows import-symbol workaround `msvc_imps_needed()` depends on unsupported command-line combinations already being rejected.

## Test/Build Signals
- Parallel and non-parallel codegen builds should produce deterministic module ordering and equivalent artifacts.
- Incremental tests should cover cache hits, post-LTO artifact copying, pre-LTO bitcode reuse, and work product storage.
- LTO tests should cover no LTO, ThinLocal, Thin, Fat, linker-plugin LTO, allocator modules, and import-only modules.
- Output tests should cover single versus multiple CGUs, explicit `--emit` paths, stdout safeguards for binary outputs, JSON artifact notifications, and cleanup with and without `save-temps`.
- Diagnostic tests should exercise worker-thread backend errors and inline assembly errors reaching the main diagnostic context.
