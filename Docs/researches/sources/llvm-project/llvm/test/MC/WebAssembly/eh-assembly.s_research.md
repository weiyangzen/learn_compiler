# Research: sources/llvm-project/llvm/test/MC/WebAssembly/eh-assembly.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/eh-assembly.s`
Purpose: extensive exception-handling syntax/printer test for both new `try_table` forms and legacy `try`/`catch` forms under `+exception-handling`. Key symbols are tags `__cpp_exception`, `__c_longjmp`, helper `foo`, and functions `eh_test`/`eh_legacy_test`; coverage includes `catch_ref`, `catch_all_ref`, `throw_ref`, `rethrow`, typed multi-value try blocks, catch-less try forms, and loop-targeted catches. Risk: text expectations are wide and coupled to printer formatting. Study note: this file is the best localized reference for Wasm EH surface syntax supported by LLVM MC.
