# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMCExpr.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMCExpr.cpp`
Purpose: implements NVPTX-specific MC expression printing for floating literals and `generic(symbol)` wrappers in emitted PTX assembly.

Key symbols/configuration: `NVPTXFloatMCExpr::create/printImpl`, `NVPTXGenericMCSymbolRefExpr::create/printImpl`, `VariantKind` formatting prefixes `0x`, `0f`, `0d`, and APFloat conversion to half/bfloat/single/double.

Dependencies/integration: depends on MC layer classes (`MCContext`, `MCAsmInfo`, `MCSymbolRefExpr`) and is used by assembly emission/printing.

Risks: `format_hex_no_prefix(API.getZExtValue(), ...)` assumes bit widths that fit this extraction path for the supported formats here. Literal text format must exactly match PTX assembler expectations.

Study notes: the half/bfloat cases deliberately print as raw bit patterns because PTX lacks direct half-literal syntax.
