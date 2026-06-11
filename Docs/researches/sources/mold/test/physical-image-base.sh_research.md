# Research: sources/mold/test/physical-image-base.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/physical-image-base.sh`
Purpose: validates `--physical-image-base` separately from virtual image base and custom section ordering. Important symbols/config: hello-world non-PIE linked with virtual `0x200000` and physical `0x800000`; segment headers and synthetic `__phys_start_foo` are inspected, then a second layout uses `--section-order`. Dependencies/integration: low-level ELF p_paddr/p_vaddr control. Risks/study notes: especially ABI/binary-tooling relevant.
