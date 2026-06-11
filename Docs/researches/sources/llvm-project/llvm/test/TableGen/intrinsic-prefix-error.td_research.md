# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-prefix-error.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-prefix-error.td`
Negative CLI test for `--intrinsic-prefix`. With `gen1` and `gen2` targets defined, asking for unknown prefix `gen3` must produce a targeted error listing known targets. This is driver validation rather than record semantics.
