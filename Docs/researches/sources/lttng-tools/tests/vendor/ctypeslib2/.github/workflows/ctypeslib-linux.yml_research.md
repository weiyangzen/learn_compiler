# Research: sources/lttng-tools/tests/vendor/ctypeslib2/.github/workflows/ctypeslib-linux.yml

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/.github/workflows/ctypeslib-linux.yml`
**Purpose:** upstream CI workflow for building, testing, and publishing coverage for the vendored Python package across OS/Python/clang matrices. **Key symbols/config:** build artifact job, matrix over `ubuntu/macos/windows`, Python `3.10`-`3.13`, clang `17`-`19`, dynamic library path setup per OS, and Coveralls parallel jobs. **Deps/integration:** not consumed by Automake, but documents expected upstream test environment for `ctypeslib2`. **Risks/study:** useful as provenance for the vendored subtree; note that it builds a test shared library and installs the built wheel before running unittests.
