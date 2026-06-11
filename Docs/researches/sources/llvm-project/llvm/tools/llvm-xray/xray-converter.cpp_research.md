# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-converter.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-converter.cpp`
Purpose: implements `llvm-xray convert`, exporting traces as raw XRay v1-style binary, YAML, or Chrome trace-event JSON.

Important symbols/configuration:
- CLI flags: `-output-format`, `-output`, `-symbolize`, `-no-demangle`/`-demangle`, `-instr_map`, `-sort`.
- `TraceConverter::exportAsYAML` serializes `YAMLXRayTrace`.
- `exportAsRAWv1` writes a little-endian file header plus record stream, skipping custom/typed events.
- Chrome export builds a stack-frame trie (`TrieNode<StackIdData>`) so emitted JSON can reference compact `sf` ids.

Dependencies/integration:
- Uses `xray-registry`, `llvm/XRay/Trace.h`, `llvm/XRay/YAMLXRayRecord.h`, instrumentation maps, and LLVM symbolization.
- Trace loading optionally sorts input by timestamp before conversion.

Risks:
- RAW export is explicitly v1-oriented and drops custom/typed events.
- Chrome event timestamps convert TSC to `double` microseconds, so very large counters can lose precision.
- JSON strings are written with `formatv` and raw symbol names; no visible escaping layer here.
- Stack id sharing across threads depends on sibling bookkeeping in the trie; subtle bugs would affect trace viewer stack reconstruction.

Study notes:
- The Chrome exporter is the most structurally interesting part: it reconstructs nesting from linear records and de-duplicates stack frames across threads.
