# Research: sources/perfetto/src/proto_utils/main.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/main.cc`
CLI wrapper for converting TraceConfig pbtxt to binary proto and back. It reads stdin or a file, dispatches on `txt_to_pb`/`pb_to_txt`, and prints usage/errors to stdout/stderr in a simple Unix-filter style. Only TraceConfig is wired in this binary despite the library supporting TraceSummarySpec too. Risk: binary output is written with `fwrite` to stdout, so misuse in terminals/pipelines can be awkward but intentional.
