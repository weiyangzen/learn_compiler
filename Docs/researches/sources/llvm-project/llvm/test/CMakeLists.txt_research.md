# Research: sources/llvm-project/llvm/test/CMakeLists.txt

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CMakeLists.txt`
- Purpose: configures LLVM’s lit test suites, shared test dependencies, feature booleans, and sub-suite registration.
- Key symbols/config: `llvm_canonicalize_cmake_booleans`, `configure_lit_site_cfg`, huge `LLVM_TEST_DEPENDS` list, `add_lit_testsuite`, `add_lit_testsuites`, and `add_subdirectory(FileCheck/TableGen/Unit)`.
- Dependencies/integration: central test build glue between LLVM tools, examples, bindings, optional features, and lit.
- Risks/study notes: dependency drift is a real maintenance risk; this file decides whether tests can run at all and whether targets appear under `check-*`.
