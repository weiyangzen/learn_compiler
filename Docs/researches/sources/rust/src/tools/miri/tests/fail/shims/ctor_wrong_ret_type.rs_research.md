# Research: sources/rust/src/tools/miri/tests/fail/shims/ctor_wrong_ret_type.rs

## Purpose
This failing test exercises Miri shim signature and argument validation for foreign functions, filesystem isolation, backtrace APIs, constructors, varargs, and platform-specific hooks. The expected diagnostic centers on calling a function with return type i32 passing return place of type (). Key exercised mechanisms include unsafe, and extern.

## Important APIs/data structures
Declared items: `fn ctor() -> i32`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, and `extern`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `ctor`, `type`, `cfg_attr`, `all`, and `any`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `rustfmt::skip`, `cfg_attr(
            all(any(
                target_os = "linux",
                target_os = "android",
                target_os = "dragonfly",
                target_os = "freebsd",
                target_os = "haiku",
                target_os = "illumos",
                target_os = "netbsd",
                target_os = "openbsd",
                target_os = "solaris",
                target_os = "none",
                target_family = "wasm",
            )),
            link_section = ".init_array"
        )`, `cfg_attr(windows, link_section = ".CRT$XCU")`, `cfg_attr(
            any(target_os = "macos", target_os = "ios"),
            // We do not set the `mod_init_funcs` flag here since ctor/inventory also do not do
            // that. See <https://github.com/rust-lang/miri/pull/4459#discussion_r2200115629>.
            link_section = "__DATA,__mod_init_func"
        )`, and `used`. Semantic dependencies include `unsafe`, and `extern`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Shim tests depend on host/target platform shims and exact foreign signature declarations; platform gating must remain aligned with the harness. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: calling a function with return type i32 passing return place of type ()`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
