# Research: sources/rust/compiler/rustc_target/src/spec/targets/x86_64h_apple_darwin.rs

## Purpose
Defines the Apple macOS `x86_64h` target, an Intel Haswell-oriented variant used especially in universal binaries. It builds from Apple's macOS x86_64h base target and then adjusts features and metadata to match Rust and clang expectations.

## Important APIs/Data Structures
The file exposes `pub(crate) fn target() -> Target`. It uses `base(Os::MacOs, Arch::X86_64h, TargetEnv::Normal)` to obtain initial `TargetOptions`, LLVM target string, and arch. It sets `max_atomic_width` to 128 and enables address, CFI, leak, and thread sanitizers through `SanitizerSet`.

## Control Flow
`target()` calls the Apple base constructor, modifies options, explicitly disables `rdrand`, `aes`, `pclmulqdq`, `rtm`, and `fsgsbase`, asserts that the base CPU is still `core-avx2`, and returns a `Target` with Apple object data layout and `mcount` set to the Mach-O symbol spelling `\u{1}mcount`.

## Dependencies
Depends on Apple base target helpers in `crate::spec::base::apple`, plus `Target`, `TargetMetadata`, `TargetOptions`, `Os`, and `SanitizerSet`. The feature string mirrors documented clang behavior for x86_64h feature masking.

## Integration Points
This spec is selected by the target registry for `x86_64h-apple-darwin`. It integrates with macOS codegen, sanitizer availability, profiling symbol emission, and universal binary workflows.

## Risks
The explicit negative feature list can suppress features even when `-Ctarget-cpu=native` would otherwise re-enable them, as noted in the file. The `assert_eq!(opts.cpu, "core-avx2")` is a guard: if Apple base defaults change, this spec must be revisited. Sanitizer support flags must stay aligned with platform runtime support.

## Test/Build Signals
Compiling rustc checks the assertion at target-construction time in tests that enumerate targets. Target JSON printing and macOS sanitizer build tests are useful signals. The comments point to clang logic, so upstream LLVM/clang target changes are a review signal.
