# Research: sources/meson/mesonbuild/compilers/cpp.py

## Purpose
`cpp.py` implements Meson's C++ compiler family. It adds C++ language options, standard-version handling, exception and RTTI flags, C++ standard-library detection, warning profiles, assertion macros, precompiled-header behavior, modules flags, Windows default libraries, and vendor-specific subclasses for GCC-like, Clang-like, MSVC-like, Intel, embedded, and specialty compilers.

## Important APIs/Data Structures
- `ALL_STDS` is the master C++ standard option list, including `c++`, `gnu++`, `vc++`, `latest`, and transitional spelling variants.
- `non_msvc_eh_options()` maps Meson's exception-handling option to non-MSVC flags or warnings.
- `CPPCompiler` is the shared C++ base subclass of `CLikeCompiler` and `Compiler`; it defines language identity, C++ sanity source, header-symbol fallback checks for classes/templates, and standard option registration.
- `_StdCPPLibMixin` detects whether the active standard library is libc++ or libstdc++ and can produce stdlib-only link flags.
- `ClangCPPCompiler`, `GnuCPPCompiler`, `IntelCPPCompiler`, and related subclasses implement GCC-style option generation.
- `VisualStudioLikeCPPCompilerMixin`, `VisualStudioCPPCompiler`, `ClangClCPPCompiler`, `IntelClCPPCompiler`, and `IntelLLVMClCPPCompiler` implement MSVC-style option generation.
- Embedded/specialty subclasses include Armclang, Arm, CCRX, TI, C2000, C6000, Metrowerks ARM, Metrowerks Embedded PowerPC, Emscripten, AppleClang, Elbrus, PGI/Nvidia HPC, and Microchip XC32.

## Control Flow
All C++ compiler objects initialize the generic `Compiler` state and C-like mixin state, then subclass constructors attach vendor warning maps and any vendor-specific state. `get_options()` starts from inherited compiler options and then adds or narrows `cpp_std`, `cpp_eh`, `cpp_rtti`, `cpp_debugstl`, Windows libraries, `importstd`, or vendor-specific standards.

Standard selection flows through `get_option_std_args()`. GCC-like and Clang-like compilers often call `_find_best_cpp_std()`, which tries the requested `-std=` spelling and then a fallback transitional spelling such as `c++2a` for `c++20`. MSVC-like compilers map Meson standard names through `VC_VERSION_MAP`, emit `/std:c++...`, and add `/permissive-` for strict ISO mode. `CPP11AsCPP14Mixin` rewrites unsupported C++11 standard requests to C++14 for compilers where that is the closest available behavior.

Compile option flow handles exception mode, RTTI, and STL debug mode. Non-MSVC compilers use `-fno-exceptions`, `-fno-rtti`, and `_GLIBCXX_DEBUG` or libc++ hardening macros. MSVC-like compilers emit `/EH...` and `/GR-`. Link option flow mostly returns Windows default libraries when targeting Windows or Cygwin.

Feature checks reuse C-like behavior, but `CPPCompiler.has_header_symbol()` retries failed C-style symbol checks by compiling a `using symbol;` snippet so class and template names can be detected. Assertion handling can inject `_GLIBCXX_ASSERTIONS` or `_LIBCPP_HARDENING_MODE` unless the compiler already defines a relevant macro.

## Dependencies
- Shared compiler infrastructure from `compilers.py`, including `Compiler`, `CompileCheckMode`, and Windows library defaults.
- C-like infrastructure from `mixins.clike`, plus vendor mixins for Apple, ARM, CCRX, TI, MSVC, GNU, Intel, Clang, Elbrus, PGI, Emscripten, Metrowerks, and XC32.
- Function attribute tables from `c_function_attributes.py`.
- Meson option classes, logging, version comparison, lazy properties, build targets, dependencies, dynamic linkers, and environment machine information.

## Integration Points
- Compiler detection instantiates the appropriate subclass based on executable identity, version, target, linker, and preprocessor defines.
- Project options such as `cpp_std`, `cpp_eh`, `cpp_rtti`, `cpp_debugstl`, `cpp_winlibs`, and `cpp_importstd` are defined here and consumed during target argument generation.
- C++ standard-library detection calls generic header and library probes and affects mixed-language links where another compiler must explicitly link the C++ runtime.
- Header-symbol and function-attribute checks feed Meson's `compiler.has_header_symbol()` and attribute APIs.
- PCH and C++ module flags are surfaced to build generation through `get_pch_use_args()` and `get_cpp_modules_args()`.

## Risks
- Standard support is version- and vendor-sensitive. Incorrect version gates or fallback mappings can reject valid projects or pass unsupported `-std=`/`/std:` flags.
- Windows option key handling must stay consistent across GCC-like and MSVC-like paths; default library options are user-visible and affect link reproducibility.
- `_StdCPPLibMixin` relies on compile checks for `_LIBCPP_VERSION` and library lookup; false detection can break mixed-language links.
- Assertion and STL debug macros can change ABI or runtime behavior, especially `_GLIBCXX_DEBUG`, so option handling must remain explicit and target-scoped.
- Embedded compiler subclasses often override only a narrow method set. Inherited GCC-like assumptions can be wrong for non-hosted toolchains.
- MSVC-like standard mapping contains best-effort behavior for older compiler versions; tests need to verify warnings and argument suppression as versions change.

## Test/Build Signals
- Configure tests should cover C++ sanity checks, `has_header_symbol()` for functions and class/template symbols, function attributes, and stdlib detection.
- Option tests should exercise `cpp_std`, `cpp_eh`, `cpp_rtti`, `cpp_debugstl`, Windows library options, and MSVC strict/permissive mappings.
- Vendor matrix builds are important for GCC, Clang, AppleClang, MSVC, clang-cl, Intel classic/LLVM, Emscripten, and at least representative embedded compilers.
- Regression tests should confirm standard fallback probing, C++ modules flags, PCH usage flags, assertion macro injection, and mixed-language stdlib-only link flags.
