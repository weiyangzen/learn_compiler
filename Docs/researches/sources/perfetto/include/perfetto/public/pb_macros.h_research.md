# Research: sources/perfetto/include/perfetto/public/pb_macros.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/pb_macros.h`
- Purpose: macro DSL for defining C structs and inline setters for protobuf messages/enums generated or handwritten in the public C API.
- Key symbols: `PERFETTO_PB_MSG`, `PERFETTO_PB_MSG_DECL`, `PERFETTO_PB_FIELD`, `PERFETTO_PB_EXTENSION_FIELD`, enum macros; internal setter/name concatenation macros for STRING/VARINT/ZIGZAG/FIXED32/FIXED64/MSG/PACKED.
- Dependencies/integration: builds on `pb_msg.h`, `pb_packed.h`, `pb_utils.h`, and `compiler.h`; all `.pzc.h` headers are authored with these macros.
- Risks/study notes: macro-generated API names are part of the public surface; STRING and PACKED fields expose begin/end nested-message helpers rather than only copy-in setters; memcpy-based fixed encoders avoid aliasing issues.
