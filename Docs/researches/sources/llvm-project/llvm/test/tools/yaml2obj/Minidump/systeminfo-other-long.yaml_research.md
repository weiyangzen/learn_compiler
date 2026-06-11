# Research: sources/llvm-project/llvm/test/tools/yaml2obj/Minidump/systeminfo-other-long.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/Minidump/systeminfo-other-long.yaml`
Purpose: negative test for oversized non-x86 `SystemInfo.CPU.Features` hex payloads. Study note: parser validates fixed-width feature blobs by string length before deeper interpretation.
