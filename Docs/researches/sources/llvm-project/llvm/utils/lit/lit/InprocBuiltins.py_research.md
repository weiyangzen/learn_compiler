# Research: sources/llvm-project/llvm/utils/lit/lit/InprocBuiltins.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/InprocBuiltins.py`
Implements many in-process shell builtins used by lit (`cd`, `pushd`, `popd`, `export`, `echo`, `mkdir`, `rm`, `umask`, `ulimit`, `:`) plus Windows-specific deletion/console handling. Role is portability infrastructure for lit’s internal shell. Risk/study: this is dense platform glue; behavior intentionally diverges from full shells and edge cases cluster around quoting, redirects, and Windows filesystem semantics.
