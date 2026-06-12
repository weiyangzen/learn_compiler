# Research: sources/meson/mesonbuild/compilers/c.py

## Purpose

`c.py` implements Meson's C compiler class hierarchy. It defines the common C compiler behavior and vendor-specific subclasses for GCC, Clang, Apple Clang, Emscripten, Armclang, MSVC, clang-cl, Intel, PGI/NVIDIA HPC, Elbrus, ARM, Microchip, CompCert, TI, Metrowerks, and Tasking compilers.

## Important APIs/Data Structures

- `ALL_STDS` lists known C and GNU C standard option values, including C23/C2y and ISO spellings.
- `CCompiler` is the base C compiler, with:
  - `attribute_check_func()` using `C_FUNC_ATTRIBUTES`.
  - `language = 'c'`.
  - no-stdlib-include args, sanity-check source, header-symbol checks, and `c_std` option registration.
- `ClangCCompiler`, `GnuCCompiler`, and `VisualStudioCCompiler` are major platform families with warning defaults, standard option handling, and Windows library options.
- `VisualStudioLikeCCompilerMixin` provides `winlibs` option/link args for MSVC-like compilers.
- Vendor classes restrict standard choices and override output, include, no-optimization, warning-as-error, instruction-set, or std-argument behavior.

## Control Flow

Compiler detection constructs one of these classes with executable list, version, machine choice, environment, linker, and optional defines/full version. Each subclass explicitly initializes `CCompiler` plus its vendor mixin, then sets warning levels or supported standards.

Build option collection calls `get_options()`, which starts from base options and updates `c_std` choices or adds `winlibs`. Target generation calls `get_option_std_args()` and `get_option_link_args()` to turn option values into compiler/linker command-line flags.

Feature checks use the inherited C-like compiler machinery. `has_header_symbol()` compiles a small program that includes the requested header and tries macro or symbol access. `attribute_check_func()` returns canned snippets used by function-attribute checks.

Embedded and vendor-specific classes override core argument methods to match non-GNU command lines, for example CCRX `-lang=c99`, XC16 `-ansi -std=...`, TI `--c11`, and Metrowerks `-lang`.

## Dependencies

- Meson option system: `options`, `OptionKey`, and `UserStdOption`.
- `MesonException`, `version_compare`, and `mlog`.
- `C_FUNC_ATTRIBUTES` from `c_function_attributes.py`.
- Many compiler mixins: Apple, C-like, CCRX, Microchip, CompCert, TI, ARM, Visual Studio, GNU, Intel, Clang, Elbrus, PGI, Emscripten, Metrowerks, and Tasking.
- Base compiler data such as `gnu_winlibs`, `msvc_winlibs`, and `Compiler`.
- Build target, dependency, environment, linker, and machine-choice types.

## Integration Points

- Compiler detection code instantiates these classes for `language='c'`.
- Meson's core option machinery exposes `c_std` and per-compiler `winlibs` through these classes.
- Build backends consume generated compile, link, include, output, PCH, warning, and standard args.
- Feature-detection APIs use the sanity source, header-symbol code, and attribute snippets.
- CMake translation can query C standard choices through the environment's C compiler options.

## Risks

- Supported-standard lists are version-sensitive and must track each compiler's real capabilities.
- Multiple inheritance requires explicit initializer ordering; new mixins can break assumptions if not initialized correctly.
- Windows library defaults differ between GNU-like and MSVC-like compilers and affect link behavior.
- Some embedded compiler argument methods diverge significantly from GNU conventions and are easy to regress.
- The base sanity source intentionally uses `class` as an identifier to ensure C mode; compilers with unusual language defaults may expose issues.

## Test/Build Signals

- Compiler sanity checks should compile the base C sanity program.
- `c_std` option tests should verify expected flags for GCC/Clang (`-std=`), MSVC (`/std:c11` or `/std:c17`), clang-cl (`/clang:-std=`), and embedded compilers.
- Windows builds should include configured `winlibs` link args.
- Attribute checks should accept all keys from `C_FUNC_ATTRIBUTES` and reject unknown names with `MesonException`.
- Vendor compiler tests should cover output, include, no-stdinc, no-optimization, and warning-as-error args where overridden.
