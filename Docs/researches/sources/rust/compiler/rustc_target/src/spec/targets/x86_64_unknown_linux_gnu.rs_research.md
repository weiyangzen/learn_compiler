# Research: sources/rust/compiler/rustc_target/src/spec/targets/x86_64_unknown_linux_gnu.rs
## Purpose
This source file defines the `x86_64_unknown_linux_gnu` rustc target specification. Its single public entry point constructs a `Target` for `x86_64-unknown-linux-gnu`, described in metadata as `64-bit Linux (kernel 3.2+, glibc 2.17+)`. The target is in the x86 family, uses `arch` value `Arch::X86_64`, declares pointer width `64`, and supplies data layout `"e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128"`. Metadata in this file reports tier `Some(1)`, host-tools support `Some(true)`, and standard-library support `Some(true)`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"x86_64-unknown-linux-gnu"`
- `arch`: `Arch::X86_64`
- `pointer_width`: `64`
- `data_layout`: `"e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128"`
- `description`: `Some("64-bit Linux (kernel 3.2+, glibc 2.17+)")`
- `tier`: `Some(1)`
- `host_tools`: `Some(true)`
- `std`: `Some(true)`
- `cpu`: `"x86-64"`
- `max_atomic_width`: `Some(64)`
- `stack_probes`: `StackProbeType::Inline`
- `supported_sanitizers`: `SanitizerSet::ADDRESS | SanitizerSet::CFI | SanitizerSet::KCFI | SanitizerSet::DATAFLOW | SanitizerSet::LEAK | SanitizerSet::MEMORY | SanitizerSet::SAFESTACK | SanitizerSet::THREAD | SanitizerSet::REALTIME`
- Mutations before returning the target:
- `base.cpu = "x86-64"`
- `base.plt_by_default = false`
- `base.max_atomic_width = Some(64)`
- `base.stack_probes = StackProbeType::Inline`
- `base.static_position_independent_executables = true`
- `base.supported_sanitizers = SanitizerSet::ADDRESS | SanitizerSet::CFI | SanitizerSet::KCFI | SanitizerSet::DATAFLOW | SanitizerSet::LEAK | SanitizerSet::MEMORY | SanitizerSet::SAFESTACK | SanitizerSet::THREAD | SanitizerSet::REALTIME`
- `base.supports_xray = true`
- Helper calls observed in the file:
- `base.add_pre_link_args(LinkerFlavor::Gnu(Cc::Yes, Lld::No), &["-m64"])`

## Control Flow
The `target()` function first prepares an options value, commonly by calling a base constructor or `TargetOptions` helper, then applies the observed assignments/helper calls, and finally returns a `Target` literal. There is no data-dependent branching in this file; construction is deterministic and all behavior is encoded in constants and option mutations. The final `Target` combines `x86_64-unknown-linux-gnu`, `Arch::X86_64`, pointer width `64`, and `cpu`="x86-64", `max_atomic_width`=Some(64), `supported_sanitizers`=SanitizerSet::ADDRESS | SanitizerSet::CFI | SanitizerSet::KCFI | SanitizerSet::DATAFLOW | SanitizerSet::LEAK | SanitizerSet::MEMORY | SanitizerSet::SAFESTACK | SanitizerSet::THREAD | SanitizerSet::REALTIME.

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `Cc`
- `LinkerFlavor`
- `Lld`
- `SanitizerSet`
- `StackProbeType`
- `Target`
- `TargetMetadata`
- `base`
Base option constructors or base helpers referenced by name:
- `base::linux_gnu::opts()`
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `x86_64_unknown_linux_gnu` available as a built-in target definition.
- `llvm_target` `x86_64-unknown-linux-gnu` and `data_layout` `"e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.
- Base options provide the platform contract inherited by this target; explicit mutations in this file specialize that contract for this exact triple.
- Linker argument helper calls integrate this target with rustc's linker command construction for the listed linker flavor(s).

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- OS/environment base options and linker flavor are integration-critical; the module relies on the named base constructor or explicit linker args for platform conventions.
- Sanitizer declarations are consumed by compiler feature checks; over-advertising support can expose non-working instrumentation modes.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `x86_64_unknown_linux_gnu` resolves to LLVM triple `x86_64-unknown-linux-gnu`, pointer width `64`, arch `Arch::X86_64`, and the visible metadata values from this file.
- The `std` metadata value `Some(true)` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Link tests or command-line inspection should verify that the expected linker flavor and pre/post-link arguments are emitted.
- Codegen smoke tests should inspect target cfgs and emitted LLVM attributes for the declared CPU/features/ABI values.
- Atomic operation tests should align with the declared `max_atomic_width` and `atomic_cas` behavior.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
