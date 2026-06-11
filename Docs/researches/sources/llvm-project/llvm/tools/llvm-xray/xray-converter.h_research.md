# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-converter.h

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-converter.h`
Purpose: declares `TraceConverter`, the format-conversion helper behind `llvm-xray convert`.

Important symbols/configuration:
- Stores a `FuncIdConversionHelper&` plus a `bool Symbolize`.
- Public methods are `exportAsYAML`, `exportAsRAWv1`, and `exportAsChromeTraceEventFormat`.

Dependencies/integration:
- Consumes `llvm::xray::Trace` and `raw_ostream`.
- Chrome export assumes per-thread sorted TSC order, called out explicitly in the comment.

Risks:
- Like other helpers in this subset, it holds the symbolizer helper by reference.
- RAW export name suggests version specificity; newer trace concepts are not represented here.

Study notes:
- Thin interface; almost all behavior lives in the implementation file.
