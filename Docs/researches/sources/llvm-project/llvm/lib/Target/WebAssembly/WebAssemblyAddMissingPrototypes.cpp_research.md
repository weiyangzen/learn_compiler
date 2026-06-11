# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAddMissingPrototypes.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAddMissingPrototypes.cpp`
- Purpose: module pass that repairs Clang-emitted prototypeless C declarations for Wasm’s strict signature model.
- Important logic: finds declarations tagged `no-prototype`, walks users through bitcasts to collect direct `CallBase`s, chooses the first observed call-site `FunctionType` as the replacement prototype, warns on conflicts, creates a replacement function, strips the attribute, and rewrites all uses.
- Integration/risk/study notes: unsupported declaration shapes are fatal; conflicting call signatures are only warned about, not reconciled; if no calls exist, the fallback is a zero-arg non-vararg signature.
