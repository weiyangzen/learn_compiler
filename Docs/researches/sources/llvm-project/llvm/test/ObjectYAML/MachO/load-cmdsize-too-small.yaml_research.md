# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/load-cmdsize-too-small.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/load-cmdsize-too-small.yaml`
Purpose: regression test for undersized Mach-O load commands not crashing `yaml2obj` and producing clear diagnostics. It covers both a known structured command (`LC_SEGMENT_64`) and an unknown numeric command with `PayloadBytes`. Risk: integer underflow/truncation in size accounting; the test also checks downstream consumers (`llvm-readobj`) report malformed objects.
