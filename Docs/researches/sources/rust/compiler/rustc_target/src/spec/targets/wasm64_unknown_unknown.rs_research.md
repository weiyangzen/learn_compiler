# Research: sources/rust/compiler/rustc_target/src/spec/targets/wasm64_unknown_unknown.rs
## Purpose
This source file defines the `wasm64_unknown_unknown` rustc target specification. Its single public entry point constructs a `Target` for `wasm64-unknown-unknown`, described in metadata as `WebAssembly`. The target is in the WebAssembly family, uses `arch` value `Arch::Wasm64`, declares pointer width `64`, and supplies data layout `"e-m:e-p:64:64-p10:8:8-p20:8:8-i64:64-i128:128-n32:64-S128-ni:1:10:20"`. Metadata in this file reports tier `Some(3)`, host-tools support `Some(false)`, and standard-library support `None, // ?`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"wasm64-unknown-unknown"`
- `arch`: `Arch::Wasm64`
- `pointer_width`: `64`
- `data_layout`: `"e-m:e-p:64:64-p10:8:8-p20:8:8-i64:64-i128:128-n32:64-S128-ni:1:10:20"`
- `description`: `Some("WebAssembly")`
- `tier`: `Some(3)`
- `host_tools`: `Some(false)`
- `std`: `None, // ?`
- `features`: `"+bulk-memory,+mutable-globals,+sign-ext,+nontrapping-fptoint"`
- `os`: `Os::Unknown`
- Mutations before returning the target:
- `options.os = Os::Unknown`
- `options.features = "+bulk-memory,+mutable-globals,+sign-ext,+nontrapping-fptoint"`
- Helper calls observed in the file:
- `options.add_pre_link_args(LinkerFlavor::WasmLld(Cc::No), &[ // For now this target just never has an entry symbol no matter the output // type, so unconditionally pass this. "--no-entry", "-mwasm64", ],)`
- `options.add_pre_link_args(LinkerFlavor::WasmLld(Cc::Yes), &[ // Make sure clang uses LLD as its linker and is configured appropriately // otherwise "--target=wasm64-unknown-unknown", "-Wl,--no-entry", ],)`

## Control Flow
The `target()` function first prepares an options value, commonly by calling a base constructor or `TargetOptions` helper, then applies the observed assignments/helper calls, and finally returns a `Target` literal. There is no data-dependent branching in this file; construction is deterministic and all behavior is encoded in constants and option mutations. The final `Target` combines `wasm64-unknown-unknown`, `Arch::Wasm64`, pointer width `64`, and `features`="+bulk-memory,+mutable-globals,+sign-ext,+nontrapping-fptoint", `os`=Os::Unknown.

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `Cc`
- `LinkerFlavor`
- `Os`
- `Target`
- `TargetMetadata`
- `base`
Base option constructors or base helpers referenced by name:
- `base::wasm::options()`
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `wasm64_unknown_unknown` available as a built-in target definition.
- `llvm_target` `wasm64-unknown-unknown` and `data_layout` `"e-m:e-p:64:64-p10:8:8-p20:8:8-i64:64-i128:128-n32:64-S128-ni:1:10:20"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.
- Base options provide the platform contract inherited by this target; explicit mutations in this file specialize that contract for this exact triple.
- Linker argument helper calls integrate this target with rustc's linker command construction for the listed linker flavor(s).

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `wasm64_unknown_unknown` resolves to LLVM triple `wasm64-unknown-unknown`, pointer width `64`, arch `Arch::Wasm64`, and the visible metadata values from this file.
- The `std` metadata value `None, // ?` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Link tests or command-line inspection should verify that the expected linker flavor and pre/post-link arguments are emitted.
- Codegen smoke tests should inspect target cfgs and emitted LLVM attributes for the declared CPU/features/ABI values.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
