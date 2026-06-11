# Research: sources/perfetto/buildtools/BUILD.gn

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/buildtools/BUILD.gn`
- Purpose: large standalone/generator-only GN file vendoring and configuring third-party libraries, test frameworks, toolchain pieces, and codegen tools needed by Perfetto.
- Important configuration: begins with `assert(perfetto_build_standalone || is_perfetto_build_generator)` and a strict `_buildtools_visibility` fence to prevent direct deps from normal source targets. Defines many `config`, `source_set`, `static_library`, and `executable` targets for gtest/gmock, Abseil, protobuf/upb/protoc, libc++/libc++abi/libunwind, benchmark, sqlite, zlib/zstd/lzma, libunwindstack, expat, linenoise, libfuzzer, LLVM demangle, gRPC helpers, OpenCSD, RE2, and PCRE2.
- Dependencies: imports GN settings from `../gn/perfetto.gni`, libc++, and sanitizers configs; many targets depend on `//gn:default_deps`. Several targets are feature-gated: `enable_perfetto_grpc`, `enable_perfetto_etm_importer`, `enable_perfetto_re2`, `enable_perfetto_pcre2`, `use_custom_libcxx`, `use_libfuzzer`, `perfetto_use_system_sqlite`.
- Integration role: this is the hermetic third-party build layer for standalone GN builds, including bundled `protoc` on the host toolchain and ABI/runtime components such as custom libc++.
- Risks: very high maintenance surface. Comments note version-specific workarounds, warning suppressions, sanitizer exclusions, output-name hacks (`libc++_perfettto`), and conflicts such as Abseil `FLAGS_v`. This file likely needs manual sync with upstream third-party versions and platform quirks.
- Study notes: treat it as several subsystems: testing, protobuf toolchain, runtime/stdlib, compression/parsing libs, unwind/demangle libs, and optional feature libraries. The comments are as important as the source lists because they explain why vendoring choices differ by platform.
