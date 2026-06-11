# Research: sources/llvm-project/llvm/tools/obj2yaml/xcoff2yaml.cpp

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/xcoff2yaml.cpp`
Purpose: XCOFF backend that serializes headers, sections, relocations, symbols, and many auxiliary symbol record variants into `XCOFFYAML::Object`.  
Important symbols/deps: `XCOFFDumper`, `dumpHeader`, templated `dumpSections`, `dumpSymbols`, and aux-symbol helpers like `dumpFileAuxSym`, `dumpCsectAuxSym`; depends on `XCOFFObjectFile`, `ObjectYAML/XCOFFYAML.h`, and LLVM error/YAML support.  
Integration/risk/study notes: symbol aux parsing is the most brittle area because behavior depends on storage class, aux count, and 32/64-bit format; the code validates expected aux counts/types and turns mismatches into hard errors, which is important for ABI/tooling fidelity.
