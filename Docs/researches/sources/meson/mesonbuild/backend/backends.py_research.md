# Research: sources/meson/mesonbuild/backend/backends.py

## Purpose

This file contains shared backend infrastructure for Meson. It defines serializable data records for regeneration, tests, cleaning, and installation, selects concrete backend implementations by name, and implements the base `Backend` class used by Ninja, Visual Studio, Xcode, and none backends.

## Important APIs/Data Structures

- `RegenInfo`, `CleanTrees`, `InstallData`, `TargetInstallData`, `InstallEmptyDir`, `InstallDataBase`, `InstallSymlinkData`, `SubdirInstallData`, and `TestSerialisation` are dataclasses or data containers serialized into Meson's private build files.
- `TestProtocol` maps test protocol strings to enum values and back.
- `get_backend_from_name()` lazily imports and constructs concrete backends for `ninja`, `vs`, versioned Visual Studio backends, `xcode`, and `none`.
- `get_genvslite_backend()` creates Visual Studio lite generation backends for supported VS versions.
- `Backend` stores the build object, environment, source/build paths, and many helper methods for path calculation, command serialization, object naming, compiler/linker arguments, tests, install data, custom target command evaluation, introspection fallback, developer environment setup, and compiler-to-generator conversion.

## Control Flow

Backend construction supports `build=None` for dummy backends used by introspection. With a real build it records environment paths and initializes processed target state.

Concrete backends override `generate()`. The base class supplies common steps they call during generation: target output paths are computed through `get_target_dir()`, `get_target_filename()`, and related helpers; generated/unity/private directories are derived from target metadata and layout options; object lists are flattened through `_flatten_object_list()` and `_determine_ext_objs()`.

Command serialization begins with `get_executable_serialisation()`, which normalizes programs, build targets, custom targets, files, wrappers, Windows PATH additions, response files, and workdirs into `ExecutableSerialisation`. `as_meson_exe_cmdline()` either returns a direct command, a `meson --internal exe` invocation, or a pickled command object depending on environment, capture/feed, wrappers, PATH requirements, and forced serialization.

Compilation/link support is layered. `generate_basic_compiler_args()` builds the base compiler argument list from no-stdlib flags, always args, warning and debug options, project/global/env args, PIC/PIE, dependency compile args, Vala GLib handling, and Fortran include requirements. Link-target paths are produced by `get_target_filename_for_linking()` and `build_target_link_arguments()`.

Test support serializes tests and benchmarks via `serialize_tests()`, `create_test_serialisation()`, and `write_test_serialisation()`. Installation support creates an `InstallData` aggregate in `create_install_data()` and fills it through target, header, man, empty-dir, data, symlink, script, subdir, and dependency-manifest generation methods.

Custom target command evaluation resolves source/output placeholders, depfiles, private dirs, build/source roots, generated-source paths, target/program command entries, and template substitutions in `eval_custom_target_command()`.

## Dependencies

This file depends on Meson's build model (`build`), dependencies, programs, compiler detection and source classification, `mesonlib` path and serialization helpers, logging, option keys, and environment objects. It also uses standard modules including `copy`, `enum`, `json`, `os`, `pickle`, `re`, `shlex`, `shutil`, `hashlib`, `Path`, `OrderedDict`, `dataclass`, `lru_cache`, and `chain`.

## Integration Points

Concrete backend modules use `Backend` as their superclass and rely on these helpers for consistent target paths, object names, command lines, test metadata, install manifests, and introspection data. Meson setup uses `get_backend_from_name()` to select the backend. Meson test/install/internal command paths consume serialized `TestSerialisation`, `InstallData`, and `RegenInfo` files. Build targets, custom targets, generated lists, compiler objects, dependency objects, and environment/coredata options all feed into this base layer.

## Risks

- Path logic is platform-sensitive, especially Windows DLL search paths, import libraries, response files, and slash normalization.
- `get_target_dir()` is cached and depends on target identity plus current layout options.
- Object filename canonicalization hashes long paths and must avoid collisions while remaining stable across regenerations.
- Install generation must keep output counts, install dirs, tags, aliases, import libraries, debug files, and optional custom targets aligned.
- `eval_custom_target_command()` performs broad string substitution and path normalization; changes can break existing custom target command lines.
- Test serialization handles cross execution, wrappers, PATH, LD_LIBRARY_PATH, DYLD_LIBRARY_PATH, and dependencies, so small changes have broad runtime effects.

## Test/Build Signals

High-value signals include full Meson backend test suites for Ninja, Visual Studio, Xcode, and none backends; tests for custom targets, generated sources, unity builds, extracted objects, PCH, Vala, Fortran modules, Windows DLL path handling, cross-built tests with exe wrappers, install manifests, dependency manifests, and introspection output. Practical smoke signals are successful `meson setup`, backend regeneration, `meson test`, `meson install --dry-run`, and introspection commands across at least one native and one cross configuration.
