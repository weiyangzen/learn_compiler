# Research: sources/perfetto/src/kallsyms/kernel_symbol_map.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/kernel_symbol_map.h`
Purpose: public API and detailed design documentation for the compressed kernel symbol map. The header explains the memory model and lookup strategy in unusual depth.

Important symbols: tunables `kSymIndexSampling`, `kTokenIndexSampling`; methods `Parse`, `Lookup`, `num_syms`, `addr_bytes`, `size_bytes`; nested `TokenTable` with `Add`, `Lookup`, `size_bytes`, `shrink_to_fit`. Integration role: parser/lookup interface consumed by symbolizer callers and benchmark/tests. Study note: comments are effectively the canonical design spec for the on-heap encoding.
