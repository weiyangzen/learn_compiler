# Research: sources/llvm-project/llvm/test/MC/PowerPC/tls-ld-obj.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-ld-obj.s`
Purpose: local-dynamic TLS object relocation test using `@got@tlsld`, `@tlsld`, and `@dtprel` modifiers. Important symbols are hidden TLS object `a` and `__tls_get_addr`; relocations cover GOT TLSLD, `R_PPC64_TLSLD`, branch call, and DTPREL high/low pieces. Integration role: validates the two-step LD sequence before per-symbol DTPREL addressing. Risk/study note: `a` is hidden/local but still exercises dynamic model syntax.
