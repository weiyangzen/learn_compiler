# Research: sources/meson/unittests/internaltests.py

## Purpose

`internaltests.py` is a broad unit test suite for Meson's internal utility functions, data structures, decorators, parser helpers, compiler argument containers, dependency helpers, platform detection, version comparison, command-line quoting, JSON schema validation, and Debian cross-file generation. Unlike platform integration tests, most tests operate directly on Meson Python APIs with fake environments and mocked external state.

## Important APIs/Data Structures

- `InternalTests(unittest.TestCase)`: single test class covering many internal modules.
- Meson utility APIs under test include `search_version`, `SimpleABC`, `FileMode.perms_s_to_bits`, `get_filenames_templates_dict`, `substitute_values`, `listify`, `extract_as_list`, `Version`, `split_args`, `join_args`, `quote_arg`, `major_versions_differ`, and `OptionKey.from_string`.
- Compiler/linker structures under test include `ClangCCompiler`, `GnuCCompiler`, `DmdDCompiler`, `VisualStudioCPPCompiler`, `MSVCCompiler`, `ClangClCompiler`, `GnuBFDDynamicLinker`, `MSVCDynamicLinker`, compiler argument containers, and library naming/search logic.
- Dependency APIs under test include `PkgConfigDependency`, `PkgConfigInterface`, `PkgConfigCLI`, `DependencyFactory`, `DependencyMethods`, and `sort_libpaths`.
- Interpreter argument validation decorators under test include `typed_pos_args`, `typed_kwargs`, `ContainerTypeInfo`, `KwargInfo`, `InvalidArguments`, `ObjectHolder`, validators, convertors, since/deprecated metadata, and default validation.
- Environment and machine APIs under test include `detect_cpu_family`, `detect_cpu`, `Environment.need_exe_wrapper()`, `PerMachine`, and `env2mfile.MachineInfo` / `dpkg_architecture_to_machine_info`.

## Control Flow

The file is organized as focused test methods. Early tests cover low-level parsing and containers: version extraction, symbolic file modes, compiler argument deduplication/order, MSVC/clang-cl Unix-argument translation, GNU linker grouping, template substitution, list flattening, and dependency-file parsing. Many tests construct fake compilers or fake environments and patch methods so no real compiler invocation occurs unless explicitly needed.

Library and pkg-config tests build temporary static libraries where necessary, patch pkg-config behavior with a fake `PkgConfigCLI`, and assert link-argument selection and filtering. Command-line tests branch on Windows vs non-Windows expectations for splitting and quoting. Logging tests patch Meson's logger file and one-time log set to verify duplicate suppression, including ANSI-formatted messages.

The typed argument tests define local decorated functions, call them with valid and invalid inputs, and assert transformed arguments or exact exception messages. Since/deprecated tests patch project Meson versions and stdout to validate warning emission for keyword availability, values, container types, and deprecated forms.

Platform detection tests patch all architecture probes at once and patch compiler define checks to verify CPU and CPU-family normalization. The final env2mfile test feeds representative `dpkg-architecture` outputs into Debian cross-file machine-info conversion while patching program lookup and environment variables, then compares all generated compilers, binaries, arguments, CMake metadata, and machine fields.

## Dependencies

The file uses Python modules for config parsing, paths, mocking, argparse, context managers, IO, JSON, operators, OS, pickle, stat, subprocess, temp files, text wrapping, typing, and unittest. It imports many Meson internals from `coredata`, compilers, linkers, interpreterbase, interpreter type checking, `mesonlib`, options, pkg-config dependencies, external programs, env2mfile, and utility modules. It also uses `get_fake_env`, `get_fake_options`, and helper decorators/functions from the unittest support files.

## Integration Points

This suite is a compatibility net for internal APIs consumed throughout Meson: compiler option ordering feeds generated command lines, template substitution feeds custom targets, dependency-file parsing feeds rebuild logic, typed argument decorators guard interpreter functions, version comparison controls dependency and feature checks, CPU detection affects machine files, and env2mfile conversion generates cross-compilation configuration. It also validates documentation-adjacent data through `data/test.schema.json` by checking every `test cases/**/test.json` file against the schema.

## Risks

The file covers a very wide surface, so unrelated internal API changes can break a single monolithic test module. Several tests assert exact error/warning strings, command quoting, and platform-specific ordering, making them sensitive to legitimate formatting or implementation changes. Some tests rely on host tools such as `gcc`, `clang`, `ar`, pkg-config, JSON schema packages, or platform-specific behavior, though many paths skip or mock missing dependencies. The env2mfile Debian cases are highly detailed and may need updates when Debian architecture mappings or Meson's machine naming choices evolve.

## Test/Build Signals

Signals include exact equality for parsed versions, file mode bits, compiler/linker argument lists, template substitution output, dependency sets, one-time log contents, sorted library paths, dependency factory ordering, JSON schema validation errors, typed argument exception messages, since/deprecated warnings, CPU normalization output, unpicklable interpreter exceptions, option key parsing, and complete `MachineInfo` structures for Debian architectures. Some tests compile temporary objects/static libraries, but most are direct Python API checks.
