# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-zero-latency-calls.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-zero-latency-calls.yaml`
Purpose: ensures zero-duration nested calls are retained in graph output. Important trace shape is func-id `2` entering and exiting at the same TSC inside func-id `1`. Dependencies are graph aggregation that must not discard zero-latency edges. Integration role is preserving structural call information even when timing is zero; risk is accidental filtering of zero-valued metrics.
