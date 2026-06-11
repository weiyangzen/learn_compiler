# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptToken.cpp

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptToken.cpp`
- Implements lexical analysis for `.rc` files via a private `Tokenizer` and the exported `tokenizeRC(StringRef, bool IsWindres)`.
- Core behavior: skip whitespace, strip optional UTF-8 BOM, remove `//` and `/* */` comments, classify/consume tokens, normalize integers, and reinterpret `begin`/`end` identifiers as block tokens.
- Important token rules: identifiers allow `.`, `/`, `\`, and `-` after the first character; integers are autodetected with `StringRef::getAsInteger`; strings support optional `L` prefix and doubled `"` escaping inside literals.
- `trimIntString()` is a key compatibility switch: in non-windres mode it strips octal-looking leading zeroes so `rc.exe`-style literals are treated as decimal/hex rather than octal.
- Errors are surfaced as `StringError` with byte-position messages for invalid tokens, unterminated comments, bad strings, or oversized integers.
- Integration role: this is the only visible producer of `std::vector<RCToken>` consumed by `RCParser`.
- Risks: the tokenizer explicitly does not handle preprocessor directives and assumes preprocessing happened earlier. It only supports ASCII-compatible text reliably. Integer scanning greedily consumes alphanumerics, so malformed literals are rejected only after full-token validation.
