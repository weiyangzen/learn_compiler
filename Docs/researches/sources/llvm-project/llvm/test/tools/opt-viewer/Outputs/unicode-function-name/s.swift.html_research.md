# Research: sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/unicode-function-name/s.swift.html

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/unicode-function-name/s.swift.html`
Purpose: per-source golden HTML for Unicode Swift operator remarks. Important detail: rendered inline remark text preserves `s.• infix(_:_)` and links to source line 3. Integration role: regression for UTF-8 handling in HTML bodies and anchors. Risk/study note: escaping must preserve both Unicode glyphs and embedded quotes.
