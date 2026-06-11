# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/formclass4.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/formclass4.s`
Purpose: companion to `formclass2.s`, but here the member offset for `g` is encoded as a plain constant form and should print as `(0x4000)`. Important configuration is the split member abbrevs: one member uses `DW_FORM_data1`, the other `DW_FORM_data2`, under DWARF v4 forms. Dependencies are Darwin assembly and `llvm-dwarfdump -debug-info -name g`; integration role is verifying form-class dispatch between constant and exprloc-style member locations. Risk/study note: the source comment says `short g`, but the visible debug strings still use `"char"` for the type-related strings; the test’s actual point is the offset form, not C++ type fidelity.
