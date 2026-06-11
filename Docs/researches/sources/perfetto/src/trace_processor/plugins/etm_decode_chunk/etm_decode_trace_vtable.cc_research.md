# Research: sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/etm_decode_trace_vtable.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/etm_decode_trace_vtable.cc`
Implements eponymous-only virtual table `__intrinsic_etm_decode_chunk` when the ETM importer buildflag is on, exposing decoded ETM elements plus derived timestamp/cycle/mapping/instruction-range metadata. Important symbols are `EtmDecodeChunkVtable::Cursor`, buffering around sync/timestamp pairing, `BestIndex` requiring `chunk_id`, and pointer-valued `instruction_range`; visible risks are likely bugs in `GetTypeMask` (`ToElementType(argv)` should probably use `type_value`) and `if (rc != SQLITE_OK || rc != SQLITE_DONE)` which is always true, plus state comments noting cumulative cycle correctness is fragile with multiple cursors.
