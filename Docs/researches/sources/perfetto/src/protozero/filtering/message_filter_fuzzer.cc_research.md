# Research: sources/perfetto/src/protozero/filtering/message_filter_fuzzer.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter_fuzzer.cc`
- Purpose: fuzz harness for the full message filter with a fixed known-valid filter bytecode blob.
- Important logic: loads `kValidFilter`, filters arbitrary input, and asserts either parse failure or output size `<=` input size.
- Dependencies: `MessageFilter`, Perfetto logging macros.
- Integration role: crash/safety coverage for tokenizer + filter-stack + rewrite pipeline under adversarial input.
- Risks: harness does not vary filter bytecode, only message input; semantic correctness is not checked beyond size/error invariants.
- Study notes: the embedded bytecode was derived from a real `perfetto.protos.Trace` filter, so this fuzz target exercises deep nested-message paths.
