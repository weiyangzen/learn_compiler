# Research: sources/llvm-project/llvm/test/MC/SystemZ/lit.local.cfg

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/lit.local.cfg`
Tiny lit gate that marks the directory unsupported unless `SystemZ` is present in `config.root.targets`. It depends on LLVM lit configuration plumbing and integrates by preventing false failures on builds without the backend. Risk is minimal; study note: this is the standard per-target test-dir enablement pattern.
