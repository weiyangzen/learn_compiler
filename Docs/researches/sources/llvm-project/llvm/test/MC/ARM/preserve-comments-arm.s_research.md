# Research: sources/llvm-project/llvm/test/MC/ARM/preserve-comments-arm.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/preserve-comments-arm.s`
Round-trip text-assembly test for `-preserve-comments -n`, comparing output against the source after normalizing `#Comment` to ARM-style `@Comment`. Important visible constructs are label-line comments, EOL comments, and `.ident ""`. This is a text streamer test, ensuring comments survive pretty-printing.
