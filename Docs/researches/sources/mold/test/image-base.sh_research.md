# Research: sources/mold/test/image-base.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/image-base.sh`
Purpose: validates `--image-base` for normal and very high addresses. Important symbols/config: hello-world non-PIE linked at `0x8000000`; section `.interp` address is checked, and on x86-64/aarch64 a `_start` executable is linked at `0xffffffff80000000`. Dependencies/integration: tests virtual-address layout control. Risks/study notes: checks use section addresses as a proxy for global image placement.
