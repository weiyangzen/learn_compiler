# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXUtilities.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXUtilities.cpp`
Purpose: miscellaneous shared NVPTX utility implementations, mostly around function argument alignment and PTX no-return emission policy.

Key symbols/configuration: hidden opt `nvptx-force-min-byval-param-align`; `getMaybeBitcastedCallee`; `getFunctionParamOptimizedAlign`; `getFunctionArgumentAlignment`; `getFunctionByValParamAlign`; `shouldEmitPTXNoReturn`.

Dependencies/integration: used by alignment-setting/lowering code and potentially by lowering/emission that needs PTX ABI decisions.

Risks: alignment policy combines ABI, linkage, address-taken status, and optional forced minimums; callers must understand these are backend policy helpers, not pure ABI queries. `shouldEmitPTXNoReturn` only handles `Function` or `CallInst`.

Study notes: the byval alignment helpers explain why some internal device functions can legally get stronger-than-ABI parameter alignment.
