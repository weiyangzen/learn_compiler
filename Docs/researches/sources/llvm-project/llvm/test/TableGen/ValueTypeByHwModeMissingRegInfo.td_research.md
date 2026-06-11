# Research: sources/llvm-project/llvm/test/TableGen/ValueTypeByHwModeMissingRegInfo.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/ValueTypeByHwModeMissingRegInfo.td`
Negative asm-matcher test for register-size inference under hardware modes. `XLenVT` and `XLenRI` define mode-dependent types/info, but `XRegs` omits `RegInfos`, so tblgen must reject it as unable to determine register size; dependency is `llvm/Target/Target.td`. This guards backend correctness when `ValueTypeByHwMode` is used without corresponding register metadata.
