# Research: sources/llvm-project/llvm/test/TableGen/template-arg-dependency.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/template-arg-dependency.td`
Purpose: checks default template arguments depending on earlier arguments and on other defaults. `class A<int a, int b = !add(a,1), int sum = !add(a,b)>` and `def A0 : A<1>;` should produce `ret = 3`. Risks/study notes: locks down left-to-right default evaluation order.
