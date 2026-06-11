# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/atom-info.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/atom-info.yaml`
Purpose: YAML Mach-O dylib fixture that contains an `LC_ATOM_INFO` load command and enough surrounding structure to let both `llvm-objdump -p` and `llvm-otool -l` report it. Important data are real-looking segment/load-command layouts and link-edit payloads. Integration role is private-header/load-command parsing for newer Mach-O metadata; risk is mostly in YAML fidelity and command naming.
