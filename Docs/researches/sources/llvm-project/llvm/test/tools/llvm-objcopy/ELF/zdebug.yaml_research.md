# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/zdebug.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/zdebug.yaml`
- Purpose: YAML-authored ELF fixture verifying `.zdebug_*` is treated as an opaque non-debug section, so `--decompress-debug-sections` must not rewrite `.zdebug_str`. The file contains `.text` plus a synthetic `.zdebug_str` payload with zlib-like bytes.
- Dependencies/integration/risk/study notes: Uses `yaml2obj`, `llvm-objcopy`, and `llvm-readelf`; gated by `# REQUIRES: zlib`. The risk area is legacy-name heuristics: the test documents that current behavior is name-insensitive unless the section is recognized as actual compressed debug metadata.
