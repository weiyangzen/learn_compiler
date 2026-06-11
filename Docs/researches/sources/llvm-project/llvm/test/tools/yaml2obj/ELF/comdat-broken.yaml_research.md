# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken.yaml`
- Purpose: shows yaml2obj can build a group with a custom group type word (`0xFF`) and numeric member section indices.
- Important symbols/configuration: `Info: foo` resolves through `Symbols`, the first `Members` entry becomes the group type, and numeric section references bypass name lookup; this is ABI-relevant because it tests raw section-index and group-flag encoding.
