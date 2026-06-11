# Research: sources/llvm-project/llvm/test/MC/Hexagon/lit.local.cfg

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/lit.local.cfg`
Tiny Lit gate that marks the directory unsupported unless `Hexagon` is in `config.root.targets`. Its only dependency is Lit’s `config` object, and it integrates by pruning the entire Hexagon MC suite on unsupported builds. Risk is negligible; study it as the target-availability switch for this subtree.
