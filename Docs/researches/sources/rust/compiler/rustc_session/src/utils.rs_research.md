# Research: sources/rust/compiler/rustc_session/src/utils.rs

## Purpose
This file provides small session utilities: profiling timer helpers, native-library metadata, canonicalized path handling, ICE-report command-line flag extraction, and Cargo invocation detection.

## Important APIs/Data Structures
`Session::timer` and `Session::time` wrap `SelfProfilerRef::verbose_generic_activity`. `NativeLib` records a native library name, optional renamed symbol, `NativeLibKind`, and optional verbatim modifier; `has_modifiers` reports whether modifiers are present. `CanonicalizedPath` stores both original and best-effort canonicalized paths. `extra_compiler_flags` extracts selected command-line flags for ICE reports. `was_invoked_from_cargo` caches whether `CARGO_CRATE_NAME` is present.

## Control Flow
`CanonicalizedPath::new` tries to canonicalize once and preserves the original on failure. `extra_compiler_flags` scans `std::env::args_os`, recognizes `-Z`, `-C`, and `--crate-type` in space-separated, equals, and glued forms, excludes noisy Cargo defaults such as metadata/extra-filename, redacts incremental paths, and returns whether defaults were excluded. `was_invoked_from_cargo` uses `OnceLock` to avoid repeated environment checks.

## Dependencies
The file depends on `Session`, self-profiling guards, `try_canonicalize`, `NativeLibKind`, serialization/stable-hash derives, `PathBuf`, `OnceLock`, and environment APIs.

## Integration Points
`NativeLib` is used by `Options.libs` and downstream linking/native-library handling. ICE reporting can call `extra_compiler_flags` to show relevant non-default flags. Diagnostics can use `was_invoked_from_cargo` to decide whether Cargo-specific suggestions are appropriate. Timer helpers are convenience wrappers for compiler phase instrumentation.

## Risks
`extra_compiler_flags` intentionally reports only a small allowlist; adding important flags requires updating constants. Redaction currently applies only to the listed option names. `was_invoked_from_cargo` deliberately ignores the `CARGO` environment variable because other build systems may define it.

## Test/Build Signals
No direct tests are present. Signals come from ICE-report formatting tests, diagnostics that condition on Cargo, native-library option serialization/link tests, and profiling output smoke tests.
