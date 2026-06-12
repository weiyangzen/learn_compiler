# Research: sources/rust/compiler/rustc_target/src/spec/targets/powerpc64_ibm_aix.rs
## Purpose
This source file defines the `powerpc64_ibm_aix` rustc target specification. Its single public entry point constructs a `Target` for `powerpc64-ibm-aix`, described in metadata as `64-bit AIX (7.2 and newer)`. The target is in the PowerPC family, uses `arch` value `Arch::PowerPC64`, declares pointer width `64`, and supplies data layout `"E-m:a-Fi64-i64:64-i128:128-n32:64-f64:32:64-S128-v256:256:256-v512:512:512"`. Metadata in this file reports tier `Some(3)`, host-tools support `Some(false)`, and standard-library support `None, // ?`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"powerpc64-ibm-aix"`
- `arch`: `Arch::PowerPC64`
- `pointer_width`: `64`
- `data_layout`: `"E-m:a-Fi64-i64:64-i128:128-n32:64-f64:32:64-S128-v256:256:256-v512:512:512"`
- `description`: `Some("64-bit AIX (7.2 and newer)")`
- `tier`: `Some(3)`
- `host_tools`: `Some(false)`
- `std`: `None, // ?`
- `max_atomic_width`: `Some(64)`
- Mutations before returning the target:
- `base.max_atomic_width = Some(64)`
- Helper calls observed in the file:
- `base.add_pre_link_args(LinkerFlavor::Unix(Cc::No), &[ "-b64", "-bpT:0x100000000", "-bpD:0x110000000", "-bcdtors:mbr:0:s", "-bdbg:namedsects:ss", // PGO and ifunc support depends on the named sections linker feature ],)`

## Control Flow
The `target()` function first prepares an options value, commonly by calling a base constructor or `TargetOptions` helper, then applies the observed assignments/helper calls, and finally returns a `Target` literal. There is no data-dependent branching in this file; construction is deterministic and all behavior is encoded in constants and option mutations. The final `Target` combines `powerpc64-ibm-aix`, `Arch::PowerPC64`, pointer width `64`, and `max_atomic_width`=Some(64).

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `Cc`
- `LinkerFlavor`
- `Target`
- `TargetMetadata`
- `base`
Base option constructors or base helpers referenced by name:
- `base::aix::opts()`
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `powerpc64_ibm_aix` available as a built-in target definition.
- `llvm_target` `powerpc64-ibm-aix` and `data_layout` `"E-m:a-Fi64-i64:64-i128:128-n32:64-f64:32:64-S128-v256:256:256-v512:512:512"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.
- Base options provide the platform contract inherited by this target; explicit mutations in this file specialize that contract for this exact triple.
- Linker argument helper calls integrate this target with rustc's linker command construction for the listed linker flavor(s).

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- OS/environment base options and linker flavor are integration-critical; the module relies on the named base constructor or explicit linker args for platform conventions.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `powerpc64_ibm_aix` resolves to LLVM triple `powerpc64-ibm-aix`, pointer width `64`, arch `Arch::PowerPC64`, and the visible metadata values from this file.
- The `std` metadata value `None, // ?` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Link tests or command-line inspection should verify that the expected linker flavor and pre/post-link arguments are emitted.
- Atomic operation tests should align with the declared `max_atomic_width` and `atomic_cas` behavior.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
