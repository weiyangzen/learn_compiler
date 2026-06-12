# Research: sources/rust/compiler/rustc_interface/src/util.rs

## Purpose

This file contains support utilities for configuring target features, running the compiler inside session globals and thread pools, loading codegen backends, providing a dummy backend, finding the installed `rustc`, and deriving output filenames. It is infrastructure glue around session initialization, backend selection, threading, and output planning.

## Important APIs/Data Structures

- `add_configuration(cfg, sess, codegen_backend)` adds `target_feature` cfgs and reliability cfgs from backend `TargetConfig`, and records stable/unstable target features on the session.
- `check_abi_required_features(sess)` warns when ABI-required features are missing or incompatible features are enabled.
- `STACK_SIZE`, `DEFAULT_STACK_SIZE`, and `init_stack_size` control compiler thread stack size using `RUST_MIN_STACK`.
- `run_in_thread_pool_with_globals` creates session globals, thread registry, jobserver proxy integration, query-cycle deadlock handling, and either a real thread pool or single-thread fallback.
- `get_codegen_backend` selects a backend by explicit name, target default, build default, `llvm`, external dylib path, sysroot backend, or dummy fallback.
- `DummyCodegenBackend` implements `CodegenBackend` for frontend/check-style operation and limited rlib/executable behavior.
- `build_output_filenames(attrs, sess) -> OutputFilenames` validates stdout conflicts, derives crate name and stem, handles `-o`, output dirs, temp dirs, split DWARF dirs, extra filenames, and incremental invocation temp suffixes.

## Control Flow

Target configuration starts by asking the backend for `TargetConfig`, extending cfg values, and warning if ABI feature constraints do not match enabled target features. Compiler execution is wrapped by `run_in_thread_pool_with_globals`: it initializes stack size, registers worker-local support, creates or reuses session globals, installs jobserver acquire/release hooks, and provides a query-cycle deadlock handler that collects active query jobs in a helper thread.

Backend loading is guarded by `OnceLock`; a backend name containing `.` is treated as a dylib path, `dummy` constructs `DummyCodegenBackend`, `llvm` uses the in-tree LLVM backend when enabled, and other names are resolved under sysroot `codegen-backends`. Output filename construction first rejects multiple stdout outputs, then derives crate-name and invocation-temp state and handles the two major cases of no explicit output file versus a user-provided `-o` file.

## Dependencies

The file depends on codegen traits and backend link/archive helpers, metadata dylib loading, jobserver/thread-pool infrastructure, query deadlock recovery, session globals, target specs, source-map inputs, session config/output structures, random base-N temporary suffixes, and crate-name parsing from `passes`.

## Integration Points

- Used during driver/session setup to run the compiler with the correct globals, stack, jobserver, and thread model.
- Backend selection feeds directly into supported crate types, target features, codegen, and link behavior.
- `DummyCodegenBackend` supports frontend-only builds and tests without a real backend.
- `build_output_filenames` feeds `TyCtxt` output filename queries and later dep-info, metadata, codegen, and linking paths.

## Risks

- Backend loading uses dynamic library symbols and an unsafe function pointer protocol; mismatched rustc/backend versions can be undefined behavior.
- Thread/session-global setup has strict lifetime and TLS assumptions, especially in the non-parallel compiler and deadlock handler.
- `RUST_MIN_STACK` parsing is fatal early; environment behavior is user-visible.
- Output naming must match rustc/Cargo expectations, and stdout handling depends on terminal detection.
- `OnceLock` means backend selection is process-global; tests or tools expecting multiple different backends in one process can hit assertions or reuse the first backend.

## Test/Build Signals

Signals include `rustc_interface` unit tests, driver tests around `-o`, `--emit`, sysroot/backend loading, target-feature cfg tests, and parallel compiler/query-cycle tests. Targeted checks include `x test compiler/rustc_interface`, run-make tests for output naming and linking, and stage builds with both LLVM and dummy/check-only paths.
