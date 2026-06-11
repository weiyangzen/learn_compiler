# Research: sources/perfetto/src/protovm/error_handling.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/error_handling.cc`
- Purpose: formats stacktrace entries for ProtoVM abort propagation.
- Key symbols: two `LogStacktraceMessage` overloads, one printf-style and one message-less fallback; both prepend `file:line`.
- Dependencies/integration: writes into `Stacktrace` used by `StatusOr<T>` abort state.
- Risks/study notes: implementation does two-pass `snprintf`/`vsnprintf` sizing; correctness depends on reinitializing `va_list` before the second format pass, which this code does.
