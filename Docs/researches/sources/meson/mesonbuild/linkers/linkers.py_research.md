# Research: sources/meson/mesonbuild/linkers/linkers.py

## purpose

`linkers.py` defines Meson's static and dynamic linker abstraction layer. It models linker capabilities, command-line flags, response-file syntax, rpath generation, import/export library support, platform-specific shared library naming, and many vendor-specific linker variants used by compiler detection and backend command generation.

## important APIs/data structures

- `StaticLinker` is the base class for archive/static-library tools.
- `DynamicLinker` is the abstract base class for shared/executable linkers.
- Mixins `PosixDynamicLinkerMixin`, `GnuLikeDynamicLinkerMixin`, and `VisualStudioLikeLinkerMixin` provide common flag families.
- Static linker classes include Visual Studio `lib`, `ar`, Apple ar, D linker, Renesas, Microchip, CompCert, TI, AIX, Metrowerks, Tasking, and OS/2 variants.
- Dynamic linker classes include Apple/ld64, GNU bfd/gold/mold, LLVM/lld, Zig, wasm, embedded toolchains, NAG, PGI/NVIDIA HPC, MSVC/lld-link/xilink, Solaris, AIX, Optlink, CUDA, Metrowerks, Tasking, and OS/2.
- Rpath helpers `prepare_rpaths`, `order_rpaths`, and `evaluate_rpath` normalize build-directory-relative runtime paths.

## control flow

Most control flow is polymorphic: backends ask the selected linker object for output arguments, search arguments, shared library flags, whole-archive wrapping, undefined-symbol policy, optimization/LTO/sanitizer/coverage flags, rpath arguments, soname arguments, import-library arguments, and response-file syntax. GNU-like and Apple rpath generation collect target rpath directories, convert build-tree paths to `$ORIGIN` or `@loader_path` relative entries, add build rpath and extra paths, compute install-rpath padding to avoid relinking, and return both linker args and rpath byte strings to remove at install time. Some constructors probe tools, such as `ArLinker` inspecting `ar -h` for deterministic/thin/rsp support and `LLVMDynamicLinker` probing whether specific flags are accepted.

## dependencies

The file depends on linker base types `ArLikeLinker` and `RSPFileSyntax`, `mesonlib` platform/version/process helpers, `EnvironmentException`, `MesonException`, `path_has_root`, and `CompilerArgs`. Type-only dependencies connect it to `Environment`, `MachineChoice`, `BuildTarget`, and compiler `LinkerOptionStyle`.

## integration points

Compiler detection instantiates these classes and stores them as the linker for a language/machine. Backends rely on the common methods to construct link commands for static libraries, shared libraries, modules, executables, PDBs, import libraries, LTO caches, sanitizer builds, coverage builds, and platform-specific rpaths/sonames. Install code later consumes rpath removal sets and AIX archive naming behavior.

## risks

The matrix of linker families is large and many methods intentionally return empty lists for unsupported features rather than raising, so behavior can differ subtly by toolchain. Runtime probing can be expensive or unreliable if a linker emits unusual diagnostics. Rpath padding is byte-length-sensitive and must remain reproducible. Prefix handling through `LinkerOptionStyle` is central; incorrect prefixing can pass flags to the compiler driver instead of the linker or vice versa. Platform conditionals for Windows, Cygwin, SunOS, AIX, macOS, OS/2, and embedded toolchains are high-risk compatibility areas.

## test/build signals

Tests should cover each linker family's generated flags for output/search/shared/whole-archive/rsp syntax, GNU/Apple/Solaris/AIX rpath outputs, soname/import-library arguments, Windows subsystem mappings, LTO/cache flags, static archive thin/deterministic support, and unsupported feature exceptions. Build signals are generated backend link command lines, successful shared/static target creation across toolchains, and install-time rpath cleanup.
