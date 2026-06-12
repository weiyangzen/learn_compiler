# Research: sources/meson/mesonbuild/compilers/asm.py

## Purpose

`asm.py` implements Meson's assembler compiler abstractions for NASM, YASM, MASM, ARMASM, TI linear assembly, and Metrowerks assemblers. It provides compiler ids, supported architectures, output/include/debug/dependency arguments, CRT linker behavior, and platform-specific object format defaults.

## Important APIs/Data Structures

- `nasm_optimization_args` maps Meson optimization levels to NASM optimization switches.
- `ASMCompiler` is the base assembler class and validates supported CPU families.
- `NasmCompiler` handles NASM object format, defines, dependency generation, include args, optimization, debug, and Visual Studio CRT link defaults.
- `YasmCompiler` extends NASM behavior but wraps execution through Meson's internal `yasm` helper for depfile generation.
- `MasmCompiler` models Microsoft `ml`/`ml64`.
- `MasmARMCompiler` models Microsoft ARM assemblers.
- `TILinearAsmCompiler` combines TI compiler mixin behavior with assembler behavior for C6000 linear assembly.
- `MetrowerksAsmCompiler`, `MetrowerksAsmCompilerARM`, and `MetrowerksAsmCompilerEmbeddedPowerPC` model Metrowerks assemblers and instruction-set options.

## Control Flow

Construction of any assembler calls `ASMCompiler.__init__()`, which checks the target CPU family against `_SUPPORTED_ARCHES` when non-empty. NASM additionally enables `b_vscrt` when linked by a Visual Studio-like linker.

Build argument methods are called by Meson's compiler abstraction during target generation. NASM chooses object format from OS and bitness, strips irrelevant Unix args, normalizes `-I` paths, emits depfile args, and emits CRT link libraries only for Visual Studio-like linkers. YASM changes debug format and wraps the executable with `meson --internal yasm`.

MASM, ARMASM, TI, and Metrowerks variants override argument syntax and capability methods to match their toolchains.

## Dependencies

- Base `Compiler` class and compiler option machinery.
- `EnvironmentException` and `get_meson_command()` from `mesonlib`.
- `OptionKey` for `b_vscrt` and OS/2 object-format option lookup.
- `VisualStudioLikeLinkerMixin` for CRT behavior.
- Metrowerks and TI mixins for vendor-specific behavior.
- `os.path` for include path normalization.

## Integration Points

- Compiler detection instantiates these classes for assembler languages.
- Backends call methods such as `get_always_args()`, `get_output_args()`, `get_dependency_gen_args()`, `get_include_args()`, and `needs_static_linker()`.
- Windows ASM-only executable/DLL links depend on NASM CRT link args.
- YASM depfile behavior integrates with Meson's internal script runner.

## Risks

- `ASMCompiler.sanity_check()` is currently a no-op and `_sanity_check_source_code()` is a stub, so assembler availability checks may be weaker than C-like compilers.
- CPU family validation is strict and depends on machine-info names matching `_SUPPORTED_ARCHES`.
- `MasmARMCompiler.compute_parameters_with_absolute_paths()` only checks `-I`, while its include method emits `-i`, which may limit path normalization.
- NASM object format selection contains platform-specific assumptions, including OS/2 handling.
- YASM wrapping changes executable command shape and must stay aligned with the internal helper.

## Test/Build Signals

- Assembler targets should receive correct object-format args such as `-f elf64`, `-f win32`, or `/nologo`.
- Dependency files should be generated for NASM/YASM where supported.
- Unsupported CPU families should raise `EnvironmentException`.
- Windows NASM links with Visual Studio-like linkers should include CRT default libraries according to `b_vscrt`.
- Include paths should become absolute when Meson computes build-directory-relative parameters.
