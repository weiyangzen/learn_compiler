# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/config.py

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/config.py`
**Purpose:** configuration object that maps CLI options into codegen/parser behavior. **Key symbols:** `CodegenConfig`, type-kind table `_type_table`, `parse_options`, module preload handling, clang option synthesis, and `cross_arch` property. **Deps/integration:** used by `clang2py.py` and `codegenerator.py`; on macOS it tries `xcrun --show-sdk-path` to seed the sysroot. **Risks/study:** macOS setup raises a runtime error if Xcode command-line tools are missing, and `cross_arch` is inferred by searching for `-target` in the flattened clang option string.
