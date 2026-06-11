# Research: sources/llvm-project/llvm/utils/indirect_calls.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/indirect_calls.py`
A Python script that runs `llvm-objdump -d` and prints functions/lines containing x86 indirect `call`/`jmp` via regex. Important symbols are `look_for_indirect()` and `main()`. Risk/study: it assumes old Python bytes/str behavior and llvm-objdump output format; on Python 3, `stdout.splitlines()` yields bytes and regex/string checks will fail unless decoded.
