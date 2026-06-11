# Research: sources/perfetto/bazel/perfetto_deps.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/perfetto_deps.bzl`
- Purpose: bzlmod module extension for Perfetto-specific third-party repositories.
- Important configuration: creates only Perfetto-owned repos (`perfetto_dep_*`) and returns `extension_metadata(reproducible = True, ...)`.
- Dependencies: sqlite/sqlite_src archives, linenoise, expat, zlib, LLVM demangle archive, and OpenCSD.
- Integration role: complements `MODULE.bazel` by handling repos that are not cleanly represented as plain `bazel_dep`s or that need custom `build_file`s.
- Risks: unlike `deps.bzl`, this extension does not register protobuf, abseil, or re2; that split is intentional but easy to overlook during version updates.
- Study notes: the metadata’s `root_module_direct_deps` list is a useful inventory of what the extension contributes.
