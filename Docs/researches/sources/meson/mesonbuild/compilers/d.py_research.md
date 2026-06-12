# Research: sources/meson/mesonbuild/compilers/d.py

## Purpose
`d.py` implements Meson's D compiler support for GDC, LDC, and DMD. It translates common Unix/C linker arguments into D compiler-driver syntax, exposes D language feature flags, handles D-specific runtime/default-library behavior, and implements size/alignment/header checks using D source snippets.

## Important APIs/Data Structures
- Argument maps such as D optimization tables, D feature tables, and CRT maps define compiler-specific flags for GDC, LDC, and DMD.
- `DmdLikeCompilerMixin` contains shared behavior for DMD-like compilers, including output/include/dependency/PIC/coverage flags, Unix-to-native argument translation, Windows/macOS link argument handling, and linker option validation.
- `DCompilerArgs` customizes `CompilerArgs` ordering and de-duplication for D include and linker flags.
- `DCompiler` is the shared D base class. It stores target architecture, generates D sanity source, adds architecture args, implements feature args, run/sizeof/alignment/header probes, and declares that D uses a static linker.
- `GnuDCompiler`, `LLVMDCompiler`, and `DmdDCompiler` implement GDC, LDC, and DMD-specific flags, warning levels, base options, runtime library defaults, response-file syntax, and assertion behavior.
- `find_ldc_dmd_frontend_version()` extracts the DMD frontend version embedded in LDC version output.

## Control Flow
DMD-like argument translation is the densest path. `_translate_args_to_nongnu()` iterates Unix-style arguments, first applying OS-specific translations, then dropping irrelevant flags such as `-pthread`, stack protector flags, and most C preprocessor `-D` values. It converts `-Wl,...`, `-l...`, static library filenames, library search paths, `-isystem`, and `-idirafter` into D driver-compatible `-L=` or `-I` forms. It tracks linker flags such as `-rpath` and `-soname` that consume a following argument so the next token is not mistaken for a search path.

`DCompiler.get_feature_args()` converts Meson D feature kwargs into compiler flags for `unittest`, `debug`, `versions`, and string import directories. Numeric debug/version identifiers are collapsed to the largest level, while named identifiers are emitted individually.

Compiler checks compile or run small D programs. `sizeof()` and `alignment()` write D code using `std.stdio.writeln()` and either cached or uncached run checks. `has_header()` maps Meson's header check concept to `import <module>;`. D-specific compile extras prepend target architecture arguments, especially for Windows and cross builds.

Concrete compilers then specialize behavior. GDC uses GNU linker style and `-shared-libphobos` outside Windows. LDC and DMD use DMD-like translation, choose different color/warning/assert flags, handle Windows CRT selection differently, and set response-file syntax according to platform/compiler capability.

## Dependencies
- Shared compiler infrastructure, `CompileCheckMode`, linker option styles, option keys, and C-like debug args from `compilers.py`.
- GNU mixin behavior for GDC, plus `CompilerArgs`, Meson logging/exceptions, version comparison, platform detection, machine info, response-file syntax, build targets, dependencies, environment, and dynamic linkers.
- D runtime libraries such as Phobos/DRuntime are referenced through compiler defaults or explicit DMD/LDC link args.

## Integration Points
- Compiler detection instantiates the correct D compiler with executable, version, architecture, linker, and optional LDC version output.
- Meson target feature kwargs for D flow through `Compiler.get_feature_args()` into this implementation.
- Dependency and pkg-config arguments often arrive in C/GNU-style form; DMD-like compilers rely on this file's translation before invoking the D compiler driver.
- Windows CRT selection integrates with Meson's `b_vscrt` option through `get_crt_val()` and compiler-specific `_get_crt_args()`.
- Linker integration depends on the compiler's `LINKER_OPTION_STYLE` and on dynamic linker methods for allow-undefined, soname, import libraries, response files, and standard shared-library args.

## Risks
- Unix-to-D argument translation must distinguish library search paths from linker-driver options. Misclassification can break rpaths, sonames, static libraries, or Windows `/` linker flags.
- D feature support varies by compiler. Missing entries in feature maps intentionally raise `EnvironmentException`, so new compiler IDs need complete feature metadata.
- Windows architecture flags differ between LDC and DMD. Incorrect `arch` handling can produce binaries for the wrong target or object format.
- Runtime library defaults differ across GDC, LDC, and DMD; changes to `-shared-libphobos`, `-link-defaultlib-shared`, or `-defaultlib=phobos2` affect link compatibility.
- `sizeof()` uses cached run results while `alignment()` uses uncached run results; cross environments without executable wrappers can fail these checks.
- LDC frontend version parsing depends on `DMD v...` text in version output; format changes can disable frontend-version-sensitive behavior.

## Test/Build Signals
- Argument translation tests should cover `-Wl`, `-l`, `-L`, `-isystem`, `-idirafter`, static libraries, rpath/soname pairs, Windows import libraries, CRT flags, and macOS install names.
- Compiler option tests should cover D unittest/debug/version/import-dir feature args, warning levels, color output, optimization levels, PIC, depfiles, coverage, and assertions.
- Configure tests should exercise D sanity checks, module import checks, `sizeof()`, and `alignment()` for GDC, LDC, and DMD where available.
- Link tests should validate Phobos/DRuntime defaults, shared-library generation, allow-undefined handling, response-file syntax, and Windows architecture/CRT combinations.
