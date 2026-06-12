# Research: sources/meson/unittests/optiontests.py

## Purpose
This file is a focused unit test suite for Meson's option model. It tests `OptionStore`, `OptionKey`, user option classes, option initialization order, subproject/yielding behavior, pending option handling, per-machine canonicalization, and host-aware path sanitization.

## Important APIs/Data Structures
- `make_machine(system)` constructs a minimal `MachineInfo` for host-path tests.
- `num_options(store)` returns the number of stored options.
- `OptionTests(unittest.TestCase)` directly instantiates `OptionStore` without the full Meson setup harness.
- Meson option classes under test include `UserStringOption`, `UserBooleanOption`, `UserComboOption`, and `UserStringArrayOption`.
- `OptionKey` represents option identity with name, optional subproject, and `MachineChoice`.
- `OptionStore` methods under test include `add_system_option()`, `add_project_option()`, `add_compiler_option()`, `initialize_from_top_level_project_call()`, `initialize_from_subproject_call()`, `set_from_configure_command()`, `set_option()`, `get_value_for()`, `get_option_and_value_for()`, `accept_as_pending_option()`, `sanitize_prefix()`, `init_builtins()`, `set_host_machine()`, and `_is_host_absolute()`.

## Control Flow
Tests build small in-memory option stores, add option definitions, apply simulated project defaults, command-line values, machine-file values, subproject calls, and configure-time changes, then assert stored values. The early tests cover basic add/set/get and `OptionKey.from_string()` parsing. Middle tests cover yielding project options, subproject overrides, configure augments, build-to-host option propagation, pending options, and buildtype/debug/optimization coupling. Later tests exercise machine canonicalization and path sanitization for Windows, POSIX, Cygwin, cross, and native hosts.

There is no build invocation; all behavior is validated against Python objects and exceptions.

## Dependencies
The file imports `mesonbuild.options` broadly, `MachineInfo` from `mesonbuild.envconfig`, and standard `os` and `unittest`. It depends on `MesonException`, `MachineChoice`, `OptionStore`, and related classes being exported by the wildcard import from `mesonbuild.options`.

## Integration Points
This suite is the low-level counterpart to machine-file and platform setup tests. `OptionStore` is the shared data structure that later configure/build flows rely on for builtin options, compiler options, project options, subproject overrides, and machine-specific values. The path sanitization tests connect option handling to cross-compilation host semantics, ensuring Windows-style paths can be accepted when the host is Windows even if the build machine is not.

## Risks
- Many tests encode precedence rules that are easy to regress: machine-file values versus project defaults, command-line overrides versus subproject defaults, root-project `:option` augments, and yielding parent values.
- `OptionKey` canonicalization differs between cross and native builds; confusing build and host machine keys can silently route options to the wrong target.
- Path validation is platform-sensitive and includes compatibility cases such as Windows root-relative paths.
- The suite uses direct internal APIs, so refactors of `OptionStore` may require careful test updates even when public CLI behavior is unchanged.

## Test/Build Signals
Passing tests signal that option keys parse and stringify correctly, values can be initialized and overridden predictably, subproject options inherit or isolate as designed, pending options are accepted only for known delayed cases, machine-specific options are canonicalized correctly, and installation path options are sanitized according to host-machine rules. Failures usually identify precise precedence or normalization regressions in `OptionStore`.
