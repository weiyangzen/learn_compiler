# Research: sources/rust/compiler/rustc_target/src/spec/targets/x86_64_wrs_vxworks.rs

## Purpose
Defines the built-in Rust target specification for 64-bit x86 VxWorks. The target is tier 3, supports `std`, does not provide host tools, and reuses the generic VxWorks base options while specializing CPU, linker, atomics, stack probes, and red-zone behavior for x86_64.

## Important APIs/Data Structures
The single API is `pub(crate) fn target() -> Target`. It constructs a `Target` with `llvm_target` set to `x86_64-unknown-linux-gnu`, `arch: Arch::X86_64`, 64-bit pointer width, and the x86_64 ELF data layout. `TargetMetadata` records tier 3 and `std: Some(true)`. `TargetOptions` are derived from `base::vxworks::opts()` and then mutated.

## Control Flow
`target()` obtains mutable base VxWorks options, sets `cpu` to `x86-64`, disables PLT-by-default and red zone, enables 64-bit atomics, adds `-m64` as a GNU C linker pre-link argument, selects inline stack probes, and returns a fully populated `Target`.

## Dependencies
Depends on `crate::spec::{Target, TargetMetadata, Arch, LinkerFlavor, Cc, Lld, StackProbeType}` and `crate::spec::base::vxworks::opts()`. It relies on the broader target-spec registry to call this constructor when the target triple is requested.

## Integration Points
The returned `Target` feeds rustc target parsing, codegen option selection, linker invocation, and cfg generation. The inline stack probe and red-zone choices affect generated function prologues; the linker argument affects all final link steps for this target.

## Risks
The `llvm_target` intentionally uses a Linux-looking triple; changing it may affect LLVM backend selection. Red-zone, stack-probe, PLT, and atomic-width settings are ABI/runtime sensitive for VxWorks. Incorrect linker flavor arguments can silently produce unusable binaries.

## Test/Build Signals
Build signals come from compiling rustc target specs and target-list generation. Practical validation is `rustc --print target-spec-json --target x86_64-wrs-vxworks` in a compiler that includes this spec, plus target metadata checks in rustc target tests.
