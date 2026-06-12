# Research: sources/meson/unittests/datatests.py

## Purpose

`datatests.py` verifies consistency between Meson's generated/static project data and documentation or editor-support assets. It checks release snippets, documented compiler and builtin options, documented CPU families, sitemap coverage, module navigation links, Vim syntax builtins, and parity between the normal interpreter and AST interpreter function namespaces.

## Important APIs/Data Structures

- `DataTests(unittest.TestCase)`: skipped when `is_tarball()` indicates a release tarball without the expected docs tree.
- `_get_section_content(name, sections, md)`: helper for extracting Markdown section bodies between headings.
- Tests use `OptionKey`, `mesonbuild.options.BUILTIN_OPTIONS`, `BUILTIN_OPTIONS_PER_MACHINE`, `mesonbuild.envconfig.known_cpu_families`, `Interpreter`, `AstInterpreter`, and fake build/environment helpers.
- `remove_module_name()` is a local helper in `test_builtin_options_documented()` that normalizes module option keys before comparison.

## Control Flow

The snippet test scans `docs/markdown/snippets`, requiring Markdown files to use two-hash headings outside fenced code blocks and rejecting unexpected non-Markdown files. Compiler option documentation opens `Builtin-options.md`, creates a fake environment, detects current C and C++ compilers, and asserts all compiler/base options appear in the document.

Builtin option documentation parses the "Universal options" and "Module options" sections, extracts option names from Markdown tables, verifies no duplicate table entries, compares the collected set to Meson's builtin option keys, and validates that the `buildtype` table matches `coredata` option-store behavior for `buildtype`, `optimization`, and `debug`.

Other tests compare documented CPU families to `known_cpu_families`, ensure every Markdown file is listed in `docs/sitemap.txt` except explicit exceptions, ensure module files are represented in navbar HTML, and use mocked interpreter initialization to compare Vim syntax builtins and AST interpreter function coverage without loading a real project.

## Dependencies

The file uses `re`, `unittest`, `itertools.chain`, `pathlib.Path`, and `unittest.mock`. It imports Meson modules for logging, depfiles, dependencies, environment/coredata/options, GNOME/pkgconfig modules, `Interpreter`, `AstInterpreter`, compiler detection, `MachineChoice`, and `OptionKey`. It uses `FakeBuild` and `get_fake_env` from `run_tests`, plus helper decorators and `is_tarball()` from `helpers.py`.

## Integration Points

This suite links Meson's implementation to documentation and support files: `docs/markdown/Builtin-options.md`, `docs/markdown/Reference-tables.md`, `docs/sitemap.txt`, `docs/theme/extra/templates/navbar_links.html`, `mesonbuild/modules/*.py`, and Vim syntax data. It also checks interpreter API alignment between `Interpreter` and `AstInterpreter`, which matters for tooling that parses Meson files without executing builds.

## Risks

Documentation parsing relies on specific Markdown heading and table formats, so harmless formatting changes can break tests. Compiler option checks cover only detected default C and C++ compilers on the current platform, not every compiler implementation. Navbar module checks use filename transformations and may need updates for new naming conventions. Mocking interpreter loading avoids full initialization cost but may miss issues that appear only during real project parsing.

## Test/Build Signals

Signals are exact set equality and membership checks across documentation, option stores, module files, and interpreter function dictionaries. The buildtype table is validated by mutating a fake environment's option store and checking derived `optimization` and `debug` values. No actual project build is performed.
