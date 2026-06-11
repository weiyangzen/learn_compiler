# Research: sources/perfetto/src/protozero/descriptor_diff/main.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/descriptor_diff/main.cc`
- Purpose: CLI wrapper around descriptor diff library.
- Key symbols/config: options `--minuend`, `--subtrahend`, `--out`, `--version`, `--help`; supports `-`/stdout output path via `dup(fileno(stdout))`.
- Dependencies/integration: uses Perfetto file IO, version, logging, and the `DescriptorDiff` library.
- Risks/study notes: requires both descriptor paths; usage string says “two protobuf descriptor” but behavior is straightforward; output write errors and input read errors are handled separately with exit code 1.
