# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptTokenList.def

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptTokenList.def`
- Central token list used by multiple `.h/.cpp` files through macro expansion.
- Splits tokens into long forms (`Invalid`, `Int`, `String`, `Identifier`, comment sentinels) and short single-character/operator forms (`{}`, `,`, arithmetic/bitwise ops, parentheses).
- `BlockBegin`/`BlockEnd` are dual-purpose: lexer also maps textual `BEGIN`/`END` identifiers to these kinds.
- Integration role: keeps token enum, parser diagnostics, verbose token-name printing, and lexer switch expansion synchronized.
- Study note: there is intentionally no token for preprocessor directives or keywords beyond `BEGIN/END`; most RC keywords remain plain identifiers and are interpreted by the parser.
