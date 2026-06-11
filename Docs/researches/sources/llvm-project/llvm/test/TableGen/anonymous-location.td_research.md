# Research: sources/llvm-project/llvm/test/TableGen/anonymous-location.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/anonymous-location.td`
Detailed-records location test for anonymous class instantiations. Accesses `A<10>.Num` and `A<11>.Num` inside `def y` and checks that the synthesized anonymous records report the use-site line, not the class definition line. It guards diagnostic/source-location fidelity.
