# Research: sources/rust/compiler/rustc_target/src/spec/targets/wasm32_wasip1_threads.rs
## Purpose
This source file defines the `wasm32_wasip1_threads` rustc target specification. Its single public entry point constructs a `Target` for `wasm32-wasi`, described in metadata as `None`. The target is in the WebAssembly family, uses `arch` value `Arch::Wasm32`, declares pointer width `32`, and supplies data layout `"e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-i128:128-n32:64-S128-ni:1:10:20"`. Metadata in this file reports tier `Some(2)`, host-tools support `Some(false)`, and standard-library support `Some(true)`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"wasm32-wasi"`
- `arch`: `Arch::Wasm32`
- `pointer_width`: `32`
- `data_layout`: `"e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-i128:128-n32:64-S128-ni:1:10:20"`
- `description`: `None`
- `tier`: `Some(2)`
- `host_tools`: `Some(false)`
- `std`: `Some(true)`
- `features`: `"+atomics,+bulk-memory,+mutable-globals"`
- `os`: `Os::Wasi`
- `env`: `Env::P1`
- Mutations before returning the target:
- `options.os = Os::Wasi`
- `options.env = Env::P1`
- `options.pre_link_objects_self_contained = crt_objects::pre_wasi_self_contained()`
- `options.post_link_objects_self_contained = crt_objects::post_wasi_self_contained()`
- `options.link_self_contained = LinkSelfContainedDefault::True`
- `options.crt_static_default = true`
- `options.crt_static_respected = true`
- `options.crt_static_allows_dylibs = true`
- `options.entry_name = "__main_void"`
- `options.singlethread = false`
- `options.features = "+atomics,+bulk-memory,+mutable-globals"`
- Helper calls observed in the file:
- `options.add_pre_link_args(LinkerFlavor::WasmLld(Cc::No), &["--import-memory", "--export-memory", "--shared-memory", "--max-memory=1073741824"],)`
- `options.add_pre_link_args(LinkerFlavor::WasmLld(Cc::Yes), &[ "--target=wasm32-wasip1-threads", "-Wl,--import-memory", "-Wl,--export-memory,", "-Wl,--shared-memory", "-Wl,--max-memory=1073741824", ],)`

## Control Flow
The `target()` function first prepares an options value, commonly by calling a base constructor or `TargetOptions` helper, then applies the observed assignments/helper calls, and finally returns a `Target` literal. There is no data-dependent branching in this file; construction is deterministic and all behavior is encoded in constants and option mutations. The final `Target` combines `wasm32-wasi`, `Arch::Wasm32`, pointer width `32`, and `features`="+atomics,+bulk-memory,+mutable-globals", `os`=Os::Wasi, `env`=Env::P1.

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `Cc`
- `Env`
- `LinkSelfContainedDefault`
- `LinkerFlavor`
- `Os`
- `Target`
- `TargetMetadata`
- `base`
- `crt_objects`
Base option constructors or base helpers referenced by name:
- `base::wasm::options()`
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `wasm32_wasip1_threads` available as a built-in target definition.
- `llvm_target` `wasm32-wasi` and `data_layout` `"e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-i128:128-n32:64-S128-ni:1:10:20"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.
- Base options provide the platform contract inherited by this target; explicit mutations in this file specialize that contract for this exact triple.
- Linker argument helper calls integrate this target with rustc's linker command construction for the listed linker flavor(s).

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- OS/environment base options and linker flavor are integration-critical; the module relies on the named base constructor or explicit linker args for platform conventions.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `wasm32_wasip1_threads` resolves to LLVM triple `wasm32-wasi`, pointer width `32`, arch `Arch::Wasm32`, and the visible metadata values from this file.
- The `std` metadata value `Some(true)` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Link tests or command-line inspection should verify that the expected linker flavor and pre/post-link arguments are emitted.
- Codegen smoke tests should inspect target cfgs and emitted LLVM attributes for the declared CPU/features/ABI values.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
