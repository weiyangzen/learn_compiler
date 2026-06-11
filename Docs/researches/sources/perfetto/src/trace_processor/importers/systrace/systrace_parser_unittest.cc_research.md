# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_parser_unittest.cc

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_parser_unittest.cc`
Purpose: unit-tests the string-level systrace tracepoint parser.

Important symbols/configuration: `ParseSystraceTracePoint` coverage for malformed input, empty names, ignored Chromium category suffixes, `trace_event_clock_sync`, and async track phases `G/H`.

Dependencies/integration: tests only `systrace_utils` parsing helpers, not storage integration.

Risks: coverage is strong for syntax but not for semantic handling in `ParseSystracePoint`; if parser grammar changes, these tests are the contract.

Study notes: useful corpus of accepted and rejected examples; especially clarifies `H|123|track|456` vs `H|123|track|event|456`.
