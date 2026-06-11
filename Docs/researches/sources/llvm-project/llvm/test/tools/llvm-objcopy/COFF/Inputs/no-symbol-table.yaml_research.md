# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/no-symbol-table.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/no-symbol-table.yaml`
Purpose: fixture for malformed COFF case where header can be adjusted to indicate no symbol table despite symbol definitions existing in YAML. Important symbols/configuration: minimal `.text` plus one static `.text` symbol. Dependencies/integration: intended for tests manipulating the raw symbol-table pointer to simulate corrupt or stripped inputs. Risks/study notes: comment explains the mismatch is deliberate.
