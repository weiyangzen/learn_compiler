# Research: sources/meson/mesonbuild/modules/simd.py

## Purpose

This file implements Meson's unstable `SIMD` module. Its single public operation, `simd.check()`, probes compiler support for selected instruction sets and creates per-instruction-set static libraries from user-provided sources when support is available.

## Important APIs/Data Structures

- `ISETS`: supported instruction set names: `mmx`, `sse`, `sse2`, `sse3`, `ssse3`, `sse41`, `sse42`, `avx`, `avx2`, and `neon`.
- `SimdModule`: extension module exposing `check`.
- `CheckKw`: typed keyword shape combining a required `compiler`, optional source lists per instruction set, and normal static-library kwargs.
- Return value: a two-element list containing the generated `StaticLibrary` targets and a `ConfigurationData` object with `HAVE_<ISET>` entries.

## Control Flow

`initialize()` returns a `SimdModule`. `check()` receives a target prefix and compiler. It separates SIMD-specific kwargs from static-library kwargs, then iterates through `ISETS`. For each instruction set with sources, it asks the compiler for instruction-set-specific args and verifies those args with `has_multi_arguments()`. Unsupported sets are logged as `NO`; supported sets are logged as `YES`, recorded in `ConfigurationData`, and used to create a static library named `<prefix>_<iset>`. The selected compile args are appended to the language-specific args key, such as `c_args`, before invoking `interpreter.build_target()`.

## Dependencies

The module depends on Meson's compiler abstraction for instruction-set flags and argument probing, `build.StaticLibrary`, `build.ConfigurationData`, logging through `mlog`, and shared typed keyword definitions for static-library sources and options.

## Integration Points

The module is consumed through `import('unstable-simd')` or equivalent module loading. Generated static libraries are ordinary Meson build targets and can be linked by later targets. The returned configuration data can feed `configure_file()` or conditional source selection.

## Risks

The instruction-set list is fixed and explicitly lacks Altivec and AVX512 support. The function assumes the language-specific args kwarg exists based on `compiler.get_language() + '_args'`; changes to static-library kwarg naming could break this cast. Probe results depend on the selected compiler and machine context, and a compiler may expose flags that still fail for a particular source file or platform ABI.

## Test/Build Signals

Useful signals include tests with fake or real compilers reporting supported and unsupported instruction sets, verification that `HAVE_<ISET>` entries are populated only for successful probes, and build tests proving generated static libraries receive both user args and instruction-set args.
