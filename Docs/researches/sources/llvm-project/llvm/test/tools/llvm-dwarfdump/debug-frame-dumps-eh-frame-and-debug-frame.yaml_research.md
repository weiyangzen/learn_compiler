# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-frame-dumps-eh-frame-and-debug-frame.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-frame-dumps-eh-frame-and-debug-frame.yaml`
Purpose: verifies `--debug-frame` dumps both `.debug_frame` and `.eh_frame` when present. The YAML only declares a generic ELF container and relies on dwarfdump behavior around frame-section enumeration; integration is command-line section selection, and the key note is that this is about inclusion policy, not frame-content decoding.
