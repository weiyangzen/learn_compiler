# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/test/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/test/BUILD.gn`
Purpose: GN-side orchestration for LLVM test configuration and `check-llvm`. Key symbols/config: template `write_lit_config`; generated `lit.site.cfg` and unit cfg with a large matrix of config values mirroring CMake expectations; many host/OS/feature conditionals; `group("test")` aggregates all binaries/libraries needed for tests; `action("check-llvm")` runs `llvm-lit` and is always dirty via a nonexistent output. Integration: this is the bridge from GN build outputs to LLVM’s lit-based test suite. Risks/study: many values are intentionally stubbed (`LLVM_ENABLE_PLUGINS`, bindings, driver/tool support), so GN test coverage can diverge from CMake behavior.
