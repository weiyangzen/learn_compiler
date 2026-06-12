# Research: sources/meson/mesonbuild/build.py

## Purpose

`build.py` is Meson's central in-memory build graph model. It defines the persistent `Build` object, install metadata records, include/source containers, all major target types, generated/custom target plumbing, dependency traversal helpers, platform-specific output naming, and serialization of `build.dat`.

## Important APIs and Data Structures

- `Build` stores projects, targets, tests, install data, dependency overrides, global/project compiler args, static linkers, development environment variables, and module tracking.
- Install/data records include `Headers`, `Man`, `EmptyDir`, `InstallDir`, `Data`, `SymlinkData`, `DepManifest`, `BuildProject`, and `TestSetup`.
- Source containers include `IncludeDirs`, `StructuredSources`, `ExtractedObjects`, `FileInTargetPrivateDir`, `FileMaybeInTargetPrivateDir`, `Generator`, and `GeneratedList`.
- Target hierarchy starts at `Target`, with `BuildTarget` for compiled targets and concrete `Executable`, `StaticLibrary`, `SharedLibrary`, `SharedModule`, `Jar`, `CompileTarget`, `CustomTarget`, `RunTarget`, `AliasTarget`, `BothLibraries`, and `CustomTargetIndex`.
- Utility APIs include `_process_install_tag()`, `get_target_macos_dylib_install_name()`, `flatten_command()`, `get_sources_string_names()`, `load()`, and `save()`.

## Control Flow

Interpreters populate a `Build` object with targets and install records. `BuildTarget.__init__()` classifies sources and generated outputs, records object files, processes link dependencies, include directories, external/internal dependencies, install options, language kwargs, and Rust dependency maps. Compiler selection is split between `process_compilers()` and `process_compilers_late()`, then `post_init()` validates source mixes, Rust structured source usage, Vala side outputs, and cached compile base args.

Linking walks through `link_with`, `link_whole`, internal dependencies, and dependency objects. Static libraries can bundle internal static dependencies; shared libraries reject non-PIC static inputs. Recursive helpers compute link dependencies, linked targets, internal static libraries, link-dependency subdirs, and RPATH directories. Concrete target subclasses then derive filenames, import libraries, aliases, install dirs, and debug side outputs according to platform, compiler, Rust crate type, and versioning fields.

Custom and generated target flow normalizes command elements through `flatten_command()`, records build target/file dependencies, expands output templates, tracks generated lists, and exposes index objects for multi-output targets. `load()` and `save()` persist the build model with `pickle`, temporarily excluding `coredata` because it is stored separately.

## Dependencies

The file depends on Meson core modules including `coredata`, `dependencies`, `mlog`, `programs`, `mesonlib`, `options`, compiler helpers, and interpreter feature gates. It uses compiler/linker abstractions, machine choices, option keys, file objects, environment paths, dependency classes, external program wrappers, and backend source-name helpers.

## Integration Points

This module is consumed by Meson interpreters, modules, and backends as the authoritative build graph. Cargo and other foreign interpreters ultimately generate Meson constructs that become these target objects. Ninja/Visual Studio/Xcode backends inspect target outputs, sources, generated lists, link dependencies, RPATHs, install metadata, and command dependencies. Install, test, dependency override, pkg-config, Rust, Vala, Java, Swift, Cython, CUDA, and cross-build logic all rendezvous here.

## Risks

Target construction is order-sensitive: dependency sources and link targets influence compiler detection, while compilers influence Rust/Vala/platform naming and link legality. Rust ABI handling has special cases for `rlib`, `dylib`, `staticlib`, `cdylib`, and `proc-macro`; mistakes can produce invalid crate names or link incorrect build/host artifacts. RPATH extraction must avoid system paths and user-specified linker RPATHs. `BothLibraries` selection, installed static-library promotion, and recursive dependency caches can change link lines across a whole build. Pickle schema changes affect `build.dat` compatibility.

## Test and Build Signals

Useful signals include Meson unit tests for target construction, install layout, generated/custom targets, `both_libraries`, Rust crate types, Vala side outputs, Java jars, cross builds, RPATH behavior, and serialization. Build backends should produce stable filenames and dependency edges on Unix, Windows/MSVC, Cygwin, Darwin, Android, OS/2, and wasm-like machines. Regression checks should verify no invalid build-machine target is installed during cross builds and no non-PIC static library is linked into shared output.
