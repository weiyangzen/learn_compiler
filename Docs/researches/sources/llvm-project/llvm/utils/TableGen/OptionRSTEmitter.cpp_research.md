# Research: sources/llvm-project/llvm/utils/TableGen/OptionRSTEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/OptionRSTEmitter.cpp`
- Purpose: `-gen-opt-rst` backend that renders `Option`/`OptionGroup` records into reStructuredText option documentation.
- Important symbols/configuration: `emitOptionRst()` groups options by `OptionGroup`, prints `.. option::` directives, emits metavariables, and appends allowed-values prose when `Values` is set.
- Dependencies: `Common/OptEmitter.h` for option ordering, `StringMap`, TableGen `Record` APIs.
- Integration role: documentation-only generator; it does not emit parser/runtime tables.
- Risks: only the first prefix is shown for multi-prefix options; group iteration follows `StringMap` ordering rather than manifest/source order; help text is normalized by appending a trailing period when missing.
- Study notes: ungrouped options are placed under an `OPTIONS` section; if `MetaVarName` is absent but `Values` exists, the emitter synthesizes `<value>`.
