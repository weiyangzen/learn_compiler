# Research: sources/llvm-project/llvm/utils/lit/tests/unit/TestRunner.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/unit/TestRunner.py`
Substantial unit test module for `lit.TestRunner`. It constructs a real `LitConfig`, discovers a custom-parser fixture suite, then tests `IntegratedTestKeywordParser` across TAG/LIST/SPACE_LIST/BOOLEAN_EXPR/INTEGER/COMMAND/CUSTOM/DEFINE/REDEFINE modes, duplicate/bad parser errors, and `applySubstitutions` including recursive expansion limits and invalid recursion values. Integration role is parser and substitution engine correctness below end-to-end CLI tests. Risk/study note: these tests assert exact error messages and `%dbg(...)` command rewriting.
