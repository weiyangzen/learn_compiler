# Research: sources/perfetto/bazel/proto_gen.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/proto_gen.bzl`
- Purpose: defines custom Bazel rules for generating Perfetto protobuf-derived C++ sources and concatenated descriptor sets.
- Important symbols/configuration: `proto_gen` rule with attrs `deps`, `plugin`, `wrapper_namespace`, `suffix`, `protoc`, `root`; `proto_descriptor_gen` concatenates descriptor-set outputs.
- Dependencies: consumes `ProtoInfo` from proto deps, invokes `protoc`, and optionally a custom plugin executable. Uses `ctx.bin_dir`, `ctx.label.workspace_root`, and `root` to support standalone, external-repo, and embedded layouts.
- Integration role: underpinning codegen used by higher-level macros in `rules.bzl` for protozero, IPC, and C++ generator outputs.
- Risks: output path rewriting is subtle. `root`, `workspace_root`, and `strip_base_path` determine both protoc import paths and output file placement; embedder path mismatches are a likely failure mode. `proto_descriptor_gen` simply `cat`s descriptor sets in order, so it assumes concatenation is valid for consumers.
- Study notes: the custom generator intentionally exposes `.cc` as default output and headers via an `OutputGroupInfo`, which explains the later filegroup wrappers in `rules.bzl`.
