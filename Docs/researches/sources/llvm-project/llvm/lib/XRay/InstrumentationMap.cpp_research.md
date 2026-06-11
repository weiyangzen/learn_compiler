# Research: sources/llvm-project/llvm/lib/XRay/InstrumentationMap.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/InstrumentationMap.cpp`
- Purpose: loads XRay sled/instrumentation maps from object files or YAML into `InstrumentationMap`.
- Key symbols/config: `loadObj`, `loadYAML`, `loadInstrumentationMap`, relocation handling, supported arch filter, and runtime-like function-id generation.
- Dependencies/integration: heavy use of LLVM Object, ELF, relocation, filesystem, and YAML support; bridges compiled binaries/test YAML into XRay tooling.
- Risks/study notes: object parsing is architecture- and format-constrained, relocation logic is nuanced, and function-id assignment intentionally mirrors runtime behavior but is duplicated here.
