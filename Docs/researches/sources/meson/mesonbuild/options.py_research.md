# Research: sources/meson/mesonbuild/options.py

## Purpose

This file defines Meson's option key model, concrete user option types, builtin option registries, compiler base option registries, and `OptionStore`, which stores, validates, mutates, and resolves effective option values across global, build-machine, host-machine, project, subproject, module, machine-file, and command-line scopes.

## Important APIs/Data Structures

- `OptionKey` is an immutable cached key containing `name`, optional `subproject`, and `MachineChoice`; it parses external strings such as `subproject:build.option`.
- `UserOption` is the generic base for concrete option values and stores name, description, default, current value, yielding/deprecation/read-only metadata, and optional parent.
- Concrete option classes include `UserStringOption`, `UserBooleanOption`, `UserIntegerOption`, `UserUmaskOption`, `UserComboOption`, `UserStringArrayOption`, `UserFeatureOption`, and `UserStdOption`.
- `BUILTIN_DIR_OPTIONS`, `BUILTIN_CORE_OPTIONS`, `BUILTIN_OPTIONS_PER_MACHINE`, `BUILTIN_DIR_NOPREFIX_OPTIONS`, and `COMPILER_BASE_OPTIONS` define known option objects.
- `OptionStore` owns `options`, `project_options`, `module_options`, `subprojects`, pending option maps, subproject augments, host path semantics, and initialization/mutation logic.

## Control Flow

Option keys are created through `OptionKey.__new__()`, cached by `(subproject, machine, name)`, and normalized with helpers such as `evolve()`, `as_root()`, `as_build()`, and `as_host()`.

Builtin initialization calls `OptionStore.init_builtins()`, which copies builtin option objects, applies prefix-sensitive defaults, and registers module/system/per-machine options. Later, compiler and project option definitions are added with `add_compiler_option()` and `add_project_option()`.

Value setting flows through `set_user_option()` and `set_option()`. These normalize build-machine fallback in native builds, accept some pending compiler/base/backend options, sanitize `prefix` and directory options, apply deprecation replacement rules, validate through each option object, update actual options or subproject augments, reject read-only changes after first invocation, and synchronize `buildtype` with `debug` and `optimization` unless custom.

Top-level setup calls `initialize_from_top_level_project_call()`, which handles prefix first, then applies project defaults, machine-file values, and command-line values in priority order. Subproject setup calls `initialize_from_subproject_call()`, merging project defaults, top-level subproject augments, subproject call defaults, and per-subproject command-line/machine-file values. `update_project_options()` reconciles parsed `meson_options.txt` results with stored project options.

## Dependencies

This file depends on `mesonlib` for path defaults, exceptions, array value parsing, `MachineChoice`, and `HoldableObject`; `mlog` for warnings/deprecations; compiler language lists loaded inside `OptionStore`; and `MachineInfo` for host path semantics. It uses `dataclasses`, `copy`, `OrderedDict`, `chain`, `itertools`, `os`, and `pathlib`.

## Integration Points

`OptionStore` is part of coredata and is queried by setup, configure, interpreters, backends, test running, install logic, module code, compiler detection, and rewriter validation. `optinterpreter.py` produces project options that are added here. CLI `-D` and `-U`, machine/native files, `project(default_options:)`, and `subproject(default_options:)` all converge on this store.

## Risks

- Native-build fallback of build-machine options to host options is compatibility behavior and can hide incorrect key usage.
- Prefix and directory normalization is platform-sensitive, especially Windows root-relative paths and paths outside prefix.
- Pending options allow values before compilers/backend options exist; incorrect acceptance can defer errors too long.
- Subproject augments, yielding options, and parent options make effective value resolution different from stored object value.
- Builtin option registries must stay synchronized with reserved-name lists, docs, completion scripts, and coredata behavior.
- Deprecated value replacement can change the target option as well as the original option.

## Test/Build Signals

Useful signals include option unit tests for `OptionKey` parsing/sorting/pickling, every `UserOption.validate_value()` path, prefix and directory defaults under `/usr`, `/usr/local`, Windows-style paths, buildtype-dependent debug/optimization changes, read-only option rejection, native versus cross per-machine behavior, pending compiler/base options, subproject default-option priority, yielding project options, deprecation warnings, and `meson configure`/`meson setup -D/-U` round trips.
