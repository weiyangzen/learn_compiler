# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/util.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/util.py`
Purpose: test harness shared by the whole suite. `ClangTest` wraps parser setup, optional macro/comment parsing, code generation into a `StringIO`, `exec()` into a namespace, and ABI comparisons via `assertSizes()` / `assertOffsets()`.

Important symbols: `_gen()`, `gen()`, `convert()`, `_get_target_with_struct_hack()`, `clang2py()`, and `run()`. Integration role: this module binds together `clangparser`, `codegenerator`, `config`, and `Library`; its size/offset assertions are the common oracle for ABI fidelity.
