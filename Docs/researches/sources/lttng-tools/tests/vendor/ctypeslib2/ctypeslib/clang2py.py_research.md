# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/clang2py.py

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/clang2py.py`
**Purpose:** CLI entry point that turns C headers into Python ctypes wrappers using the vendored codegen stack. **Key symbols/config:** `Input`/`Output` context managers, `_make_parser`, kind filtering (`acdefmstu`), library/module/regex/symbol options, and `main()` calling `translate_files`. **Deps/integration:** layers argparse and file handling around `ctypeslib.codegen`; used by `atom.mk` for generated bindings. **Risks/study:** in `Input.__init__`, stdin-backed temp files are stored in a local `_stdin` variable instead of `self._stdin`, so cleanup on `__exit__` will not remove them.
