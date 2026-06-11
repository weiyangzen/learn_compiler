# Research: sources/perfetto/gn/perfetto_cpp_blob_header.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_cpp_blob_header.gni`
Generic action template for scripts that generate C++ headers containing embedded blobs, with optional `--gen-dir` path forwarding and automatic include-dir propagation through a generated config. It is used by higher-level helpers such as proto descriptor and amalgamated SQL generation. Main risk/study point is path rebasing and generator substitution: external GN->Bazel/Soong translators are expected to rewrite `gen-dir` paths.
