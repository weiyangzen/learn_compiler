# Research: sources/rust/src/tools/rustfmt/tests/source/cfg_if/detect/os/freebsd/mod.rs

## Purpose
Formatting fixture copied from or modeled after `cfg_if` target-detection code. It stresses rustfmt on conditional compilation, architecture/OS-specific modules, macros, extern blocks, and low-level feature detection code.

## Important APIs/Data Structures
Important visible items include `check_for`, `auxvec`, `aarch64`, `arm`, `powerpc`, `self::aarch64::check_for`, `self::arm::check_for`, `self::powerpc::check_for`, `crate::arch::detect::Feature`. The source often uses `cfg`, `cfg_if!`, platform intrinsics, or target-specific functions.

## Control Flow
Rustfmt fixture tests parse this source and compare formatted output against an expected target. Conditional items remain in the syntax tree as source text; rustfmt formats all reachable text in the fixture rather than executing target detection.

## Dependencies
Depends on rustfmt parsing/formatting support for attributes, macros, unsafe/extern syntax, and nested modules. It does not need the target platform to compile during formatting tests.

## Integration Points
Integrates with `format_files_find_new_files_via_cfg_if` and general `tests/source` fixture comparison paths in `src/test/mod.rs`.

## Risks
Target-specific code can contain syntax that is rarely exercised on the host platform. Formatting changes around attributes, macros, or extern blocks can affect these fixtures broadly.

## Test/Build Signals
Signal is a clean source-to-target fixture comparison and successful discovery of new files through cfg-if style module declarations.
