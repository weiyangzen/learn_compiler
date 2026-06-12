# Research: sources/rust/tests/rustdoc-html/doc-cfg/all-targets.rs

## Purpose
- Rustdoc HTML regression fixture focused on `all-targets`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-cfg/all-targets.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 139 source lines.

## Important APIs/Data Structures
- `fn foo`
- `fn bar`
- `fn baz`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(doc_cfg)]`
- attribute `#[doc(cfg(any( target_env = "gnu", target_env = "macabi", target_env = "mlibc", target_env = "msvc", target_env = "musl", target_env = "newlib", target_env = "nto70", target_env = "nto71", target_env = "nto71_iosock", target_env = "nto80", target_env = "ohos", target_env = "relibc", target_env = "sgx", target_env = "sim", target_env = "p1", target_env = "p2", target_env = "p3", target_env = "uclibc", target_env = "v5", target_env = "fake_env", )))]`
- attribute `#[doc(cfg(any( target_arch = "aarch64", target_arch = "amdgpu", target_arch = "arm", target_arch = "arm64ec", target_arch = "avr", target_arch = "bpf", target_arch = "csky", target_arch = "hexagon", target_arch = "loongarch32", target_arch = "loongarch64", target_arch = "m68k", target_arch = "mips", target_arch = "mips32r6", target_arch = "mips64", target_arch = "mips64r6", target_arch = "msp430", target_arch = "nvptx64", target_arch = "powerpc", target_arch = "powerpc64", target_arch = "riscv32", target_arch = "riscv64", target_arch = "s390x", target_arch = "sparc", target_arch = "sparc64", target_arch = "spirv", target_arch = "wasm32", target_arch = "wasm64", target_arch = "x86", target_arch = "x86_64", target_arch = "xtensa", target_arch = "fake_arch", )))]`
- attribute `#[doc(cfg(all( target_os = "aix", target_os = "amdhsa", target_os = "android", target_os = "cuda", target_os = "cygwin", target_os = "dragonfly", target_os = "emscripten", target_os = "espidf", target_os = "freebsd", target_os = "fuchsia", target_os = "haiku", target_os = "helenos", target_os = "hermit", target_os = "horizon", target_os = "hurd", target_os = "illumos", target_os = "ios", target_os = "l4re", target_os = "linux", target_os = "lynxos178", target_os = "macos", target_os = "managarm", target_os = "motor", target_os = "netbsd", target_os = "none", target_os = "nto", target_os = "nuttx", target_os = "openbsd", target_os = "psp", target_os = "psx", target_os = "qurt", target_os = "redox", target_os = "rtems", target_os = "solaris", target_os = "solid_asp3", target_os = "teeos", target_os = "trusty", target_os = "tvos", target_os = "uefi", target_os = "vexos", target_os = "visionos", target_os = "vita", target_os = "vxworks", target_os = "wasi", target_os = "watchos", target_os = "windows", target_os = "xous", target_os = "zkvm", target_os = "unknown", target_os = "fake_os", )))]`
- test directive `//@ has all_targets/fn.foo.html \`
- test directive `//@ has all_targets/fn.bar.html \`
- test directive `//@ has all_targets/fn.baz.html \`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-cfg`

## Risks
- Wasm assertions are sensitive to target features, linker defaults, exported/imported symbol naming, and LLVM tool output formatting.
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has all_targets/fn.foo.html \`
- directive `//@ has all_targets/fn.bar.html \`
- directive `//@ has all_targets/fn.baz.html \`
