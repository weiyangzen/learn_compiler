# Research: sources/llvm-project/llvm/test/Object/X86/obj2yaml-dup-section-name.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/obj2yaml-dup-section-name.s`
Purpose: checks that `obj2yaml` disambiguates duplicate ELF section names produced by two COMDAT `.text.foo` sections and matching group/relocation sections. Important visible config is the use of `.section ...,"axG",@progbits,sym1,comdat` and the expected synthetic names like `'.text.foo (1)'` and `'.group (1)'`. Risk/study note: name disambiguation must stay consistent across section references (`Members`, `Info`) and symbol `Section` fields.
