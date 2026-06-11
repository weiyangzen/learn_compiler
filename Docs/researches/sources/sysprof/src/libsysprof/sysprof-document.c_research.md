# Research: sources/sysprof/src/libsysprof/sysprof-document.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document.c`
- Purpose: core capture-document loader, indexer, query surface, symbolization entrypoint, and async/save orchestration for Sysprof capture files.
- Key symbols/configuration: `SysprofDocument` stores mapped capture bytes, sorted `frames`, per-frame-type `EggBitset` indexes, process/mount/symbol tables, `SysprofCaptureFileHeader`, and `busy_count`; `MAX_STACK_DEPTH` caps UI-facing symbol listing; `swap_*()` helpers implement endianness handling.
- Dependencies/integration: heavily integrated with `GListModel`, `GMappedFile`, `libdex`, `EggBitset`, frame-specific document types, mount/process/symbolizer internals, capture ABI structs from `sysprof-capture.h`, and timsort for stable time ordering. It feeds callgraph generation, traceable listing, file reconstruction, process info, counters, marks, and serialized symbol caches.
- Risks/study notes: `sysprof_document_catalog_marks()` computes “median” from insertion order without sorting durations first; `sysprof_document_symbolize_traceable()` uses `g_alloca(sizeof * n_symbols)` so caller size directly affects stack usage; frame scan tolerates malformed input by truncating processing after warnings; `egg_bitset_add(self->pids, pid)` treats `pid` as unsigned index, so negative PIDs would be pathological; `sysprof_document_list_files()` iterates a hash table, so returned order is nondeterministic.
