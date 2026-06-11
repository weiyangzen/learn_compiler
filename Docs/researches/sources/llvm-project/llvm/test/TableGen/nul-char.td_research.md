# Research: sources/llvm-project/llvm/test/TableGen/nul-char.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/nul-char.td`
Purpose: validates that NUL bytes are rejected even when injected into source through preprocessing (`tr '@' '\0'`). Important configuration is the RUN pipeline that rewrites the file to `%t`, and `ERROR1` checks for repeated “treated as space” diagnostics plus a downstream parse error; integration is lexical input validation. Risks/study notes: this is a hardening test against embedded-NUL handling, including behavior inside comments and tokens.
