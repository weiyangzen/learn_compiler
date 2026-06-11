# Research: sources/systemtap/testsuite/systemtap.apps/multiparams.java

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.apps/multiparams.java`
- Java test app exercising a method with 10 heterogeneous parameters, including object, string, integral, floating, and null object cases.
- Important symbols: `printMessage10`, custom `toString`, and `main` with a 20-second delay before invocation.
- Integration role: deterministic JVM target for SystemTap Java argument decoding/probe tests.
- Risks/study notes: the sleep suggests attach-before-execute timing is intentional.
