# Research: sources/perfetto/src/kallsyms/kernel_symbol_map.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/kernel_symbol_map.cc`
Purpose: parses `/proc/kallsyms` into a compressed in-memory symbol table optimized for lookup speed and low memory. It tokenizes symbol names, delta-encodes addresses, varint-encodes symbol/token streams, and uses sparse indices.

Important symbols/algorithms: `ForEachSym` FSM parser over raw file contents; `Tokenize` preserves underscore structure; `KernelSymbolMap::TokenTable` stores tokens with high bit as terminator and sparse offset index; `Parse` filters to nonzero text symbols, strips ARM mapping symbols and `.cfi`/`.cfi_jt` suffixes, frequency-sorts tokens to favor short varints, and builds `buf_` plus `index_`; `Lookup` binary-searches sparse symbol index then linearly scans within `kSymIndexSampling`, reconstructing names from token IDs.

Dependencies: file utilities, paged memory, `protozero::proto_utils` varint helpers, logging/metatrace. Integration role: core symbol lookup engine used by `LazyKernelSymbolizer`. Risks/study notes: comments note ASCII-only token assumption and 128-char symbol truncation; 32-bit relative address storage assumes symbols fit within a 4 GiB span from `base_addr_`; large gaps beyond `kSymMaxSizeBytes` intentionally suppress false positives.
