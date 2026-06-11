# Research: sources/mold/lib/demangle.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/demangle.cc`
- Purpose: language-specific symbol demangling helpers for C++ and Rust.
- Important symbols: `demangle_cpp`, `demangle_rust`; thread-local reusable buffers.
- Dependencies/integration: uses `abi::__cxa_demangle` off Windows and bundled `rust-demangle`; returns `std::optional<std::string_view>`.
- Risks/study notes: returned string views point into thread-local buffers with limited lifetime; Windows C++ demangling is explicitly unimplemented.
