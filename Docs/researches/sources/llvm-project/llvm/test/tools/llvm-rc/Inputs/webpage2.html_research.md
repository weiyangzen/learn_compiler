# Research: sources/llvm-project/llvm/test/tools/llvm-rc/Inputs/webpage2.html

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-rc/Inputs/webpage2.html`
Minimal HTML containing an `<img src="kittens.bmp">` and a comment stating it should not embed the image. Purpose is to test that `llvm-rc` does not recursively embed external assets referenced by HTML. Study note: the comment is effectively part of the test specification.
