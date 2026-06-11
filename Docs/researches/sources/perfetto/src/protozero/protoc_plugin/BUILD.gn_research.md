# Research: sources/perfetto/src/protozero/protoc_plugin/BUILD.gn

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/protoc_plugin/BUILD.gn`
Purpose: GN definitions for four host-side protoc plugins. Important targets: `protozero_plugin`, `cppgen_plugin`, `protozero_c_plugin`, and `protozero_rust_plugin`; all depend on `default_deps`, `protoc_lib`, and `src/base`. Integration role: build-system entry point for code generation producing `.pbzero.h`, `.gen.{h,cc}`, `.pzc.h`, and `.pz.rs`.
