# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/malformed.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/Offloading/Inputs/malformed.yaml`
Purpose: intentionally malformed offload YAML with absurd `EntryOffset` and embedded cubin payload `deadbeef`. Important fields are still structurally valid enough to reach parser/validator code. Integration role is error-path coverage for offload container parsing; risk is parser hardening changing exact failure behavior.
