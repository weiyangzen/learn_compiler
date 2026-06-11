# Research: sources/llvm-project/llvm/unittests/MC/SystemZ/SystemZAsmLexerTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/SystemZ/SystemZAsmLexerTest.cpp`
- Purpose: exercises SystemZ assembler lexing/parsing differences between Linux syntax and z/OS/HLASM-flavored syntax.
- Important symbols/configuration: `SystemZAsmLexerTest` builds a parser stack manually and provides helpers for token/value assertions. Derived fixtures switch triples (`s390x-ibm-linux` vs `s390x-ibm-zos`). Tests cover comment handling, `#/@/$/?` in identifiers, integer/float forms, HLASM `*` comments, current-PC syntax rejection, string/char literal rejection, symbol validity, and z/OS uppercasing of labels.
- Dependencies/integration/risk/study notes: this is parser-policy coverage more than instruction parsing. It documents target-dependent lexer flags and name canonicalization, so it is important for compatibility with existing assembler dialects.
