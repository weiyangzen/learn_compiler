# Research: sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/basic/style.css

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/basic/style.css`
Purpose: golden stylesheet shared by generated opt-viewer HTML outputs. Important symbols: table layout classes, pass-state colors (`column-entry-red/green/white/yellow`), tooltip styling, and appended Pygments token classes. Integration role: rendering baseline for all HTML goldens. Risk/study note: includes generated syntax-highlighting CSS, so edits should preserve compatibility with Pygments class names emitted by the renderer.
