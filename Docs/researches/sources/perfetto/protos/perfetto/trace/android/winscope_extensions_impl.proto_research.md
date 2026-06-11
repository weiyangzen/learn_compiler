# Research: sources/perfetto/protos/perfetto/trace/android/winscope_extensions_impl.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/winscope_extensions_impl.proto`
Purpose: concrete Winscope extensions bound onto `WinscopeExtensions`. Key symbols: `WinscopeExtensionsImpl` and eight extension fields for IME traces, viewcapture, Android input, WM entry, SF layer patch, and WM patch. Dependencies: public import of `winscope_extensions.proto` plus multiple Android/WM proto imports. Integration role: bridges legacy/full trace formats and patch messages into a unified extension-based transport. Risks/study: extension numbers are ABI-sensitive; readers need descriptors to resolve them.
