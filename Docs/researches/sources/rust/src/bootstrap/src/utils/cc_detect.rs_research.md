# Research: sources/rust/src/bootstrap/src/utils/cc_detect.rs

## Purpose
`cc_detect.rs` probes and records C/C++ compilers, archivers, and ranlib tools for bootstrap targets. It centralizes target-specific compiler defaults so later build steps can use `Build`'s populated compiler maps instead of probing ad hoc.

## Important APIs and Data Structures
`fill_compilers` chooses the target set that needs probing based on the active subcommand. `fill_target_compiler` fills `Build.cc`, `Build.cxx`, `Build.ar`, and `Build.ranlib` for a single `TargetSelection`. `new_cc_build` constructs a configured `cc::Build` with bootstrap defaults. `default_compiler` handles Android NDK, OpenBSD old GCC fallback, mips musl cross compiler names, musl-root compiler lookup, and WASI SDK compiler lookup. `ndk_compiler` builds the NDK clang/clang++ path. `Language` distinguishes C from C++ and maps to GCC and clang executable names.

## Control Flow
`fill_compilers` starts from hosts and the build host for non-building subcommands, or all configured targets plus hosts and build host for normal builds. For each target, `fill_target_compiler` creates a C `cc::Build`, applies configured `target.<triple>.cc` or a target-specific default, resolves the compiler and archiver, and records them. It then creates a C++ `cc::Build`, applies configured/default C++ compiler or accepts auto-detection, and records C++ when configured, detected, or required for VxWorks. Verbose mode prints resolved tools and flags.

## Dependencies
The module depends on `Build`, `TargetSelection`, `CLang`, `GitRepo`, `BootstrapCommand`, `command`, and the external `cc` crate. It reads target-specific config from `Build.config` and calls `Build` helper methods for CRT mode, musl root, and C flag assembly.

## Integration Points
`Build::new` calls `fill_compilers` early. Later methods in `lib.rs` consume the resulting maps through `cc`, `cc_tool`, `cxx_tool`, `ar`, `ranlib`, `linker`, and flag helpers. Android and WASI path logic integrates with config fields and `WASI_SDK_PATH`.

## Risks
Target string matching is brittle and must stay aligned with platform support. `cfg.get_compiler()` can invoke `cc` crate probing and may fail if host tools are missing. WASI panics on CI when SDK configuration is missing. OpenBSD fallback parses version output textually. C++ compiler absence is tolerated for some pure target builds but can surface later when a host or libunwind path needs C++.

## Test and Build Signals
The companion tests cover NDK path construction, language executable names, generic `cc::Build` creation, WASI default compiler selection, generic fallback behavior, configured tool insertion, unconfigured tool probing, and multi-target fill behavior. Runtime build signals include verbose `CC_`, `CFLAGS_`, `CXX_`, `CXXFLAGS_`, and `AR_` lines.
