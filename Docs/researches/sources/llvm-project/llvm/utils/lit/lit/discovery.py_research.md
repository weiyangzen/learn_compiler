# Research: sources/llvm-project/llvm/utils/lit/lit/discovery.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/discovery.py`
Discovers suites, local configs, and tests by walking filesystem trees and loading `lit.cfg` / `lit.site.cfg` / `lit.local.cfg`. Important functions are `getTestSuite`, `getLocalConfig`, `getTestsInSuite`, and `find_tests_for_inputs`; it depends on `TestingConfig`, `Test`, and `util.abs_path_preserve_drive`. Study notes: supports config remapping via builtin `config_map`, nested suites, standalone tests, and config deep-copy inheritance. Risk: dynamic config execution plus mixed source/exec trees makes discovery subtle.
