# Research: sources/perfetto/gn/standalone/toolchain/BUILD.gn

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/BUILD.gn`
- Main standalone toolchain definition. It derives host compiler tools, guesses cross-compilation target triplets/sysroots, defines generic `gcc_like_toolchain`, instantiates target/host/WASM toolchains, and provides a separate MSVC toolchain.
- Important symbols are the many GN args (`cc`, `cxx`, `target_triplet`, `sysroot`, `extra_*flags`) and the concrete `tool("cc"/"cxx"/"link"/...)` command templates. Risks: many branches encode platform assumptions, strip/linker behavior differs by OS, and cross-toolchain correctness depends on inferred triplets and sysroots.
