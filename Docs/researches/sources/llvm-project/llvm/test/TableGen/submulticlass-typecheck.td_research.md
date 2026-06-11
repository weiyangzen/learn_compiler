# Research: sources/llvm-project/llvm/test/TableGen/submulticlass-typecheck.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/submulticlass-typecheck.td`
Purpose: negative test for type mismatch propagation through multiclass inheritance. `multiclass C<bits<4> op> : B<op>;` forwards a `bits<4>` actual into `B<bits<8> op>`, and the error points at `C::op`. Risks/study notes: useful for understanding where template type errors are attributed in nested multiclass stacks.
