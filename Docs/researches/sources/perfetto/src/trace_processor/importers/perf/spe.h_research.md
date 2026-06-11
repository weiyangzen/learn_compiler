# Research: sources/perfetto/src/trace_processor/importers/perf/spe.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/spe.h`
- Purpose: constants, enums, and bitfield helpers for parsing Arm SPE packets/headers.
- Key symbols: packet/index enums (`AddressIndex`, `CounterIndex`, `DataSource`, `ExceptionLevel`), `ShortHeader`/`ExtendedHeader` decoders, `ToEnum`, packet payload helpers, and typed payload views like `InstructionVirtualAddress`.
- Dependencies/integration: pure parsing utility layer used by SPE tokenizer/parser; ties directly to SPE binary packet format.
- Risks/study notes: invalid enum values collapse to `kUnknown`; `GetPayloadSize` derives size from header bits and is central to safe stream walking; this file is effectively ABI documentation for SPE support.
