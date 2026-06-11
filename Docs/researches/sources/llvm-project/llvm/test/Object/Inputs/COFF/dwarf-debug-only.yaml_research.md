# Research: sources/llvm-project/llvm/test/Object/Inputs/COFF/dwarf-debug-only.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/dwarf-debug-only.yaml`
Purpose: canned PE/COFF image carrying mostly empty runtime sections plus a populated `.buildid` and a tiny `.debug_info` section. Important configuration is the large RVA map in the optional header and the debug-only `.debug_info` content `DEADBEEFBAADF00D`; integration role is as a reusable fixture for readers that must tolerate sparse sections and debug content without full program data. Study note: section RVAs and sizes are the main ABI-relevant fields here, not the empty payloads.
