# Research: sources/perfetto/src/protozero/filtering/filter_bytecode_parser_fuzzer.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_bytecode_parser_fuzzer.cc`
- Purpose: libFuzzer harness for parser robustness, with checksum assistance to improve path coverage.
- Important logic: `LoadBytecodeWithChecksum` repacks arbitrary input as 32-bit words plus valid FNV checksum; `FuzzBytecodeParser` uses that path 75% of the time and raw arbitrary bytes otherwise.
- Dependencies: `FilterBytecodeParser`, `PackedVarInt`, `FnvHasher`.
- Integration role: targets parser crash-resistance and malformed-input handling, especially around checksum, bounds, and `Query` safety after failed loads.
- Risks: checksum-help path chunks input in `sizeof(uint32_t)` strides and always `memcpy`s 4 bytes, so fuzz corpus shape matters; this harness exercises parser behavior, not semantic correctness.
- Study notes: the smoke-test `Query` set highlights historically sensitive field/message IDs, including large values and direct-index boundary values.
