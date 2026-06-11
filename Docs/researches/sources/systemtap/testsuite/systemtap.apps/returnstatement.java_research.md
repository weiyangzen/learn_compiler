# Research: sources/systemtap/testsuite/systemtap.apps/returnstatement.java

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.apps/returnstatement.java`
- Java fixture invoking overloaded `printMessage` methods for many primitive types after a startup delay.
- Important symbols: eight overloads of `printMessage` and `main` initializing one value per primitive-ish type.
- Integration role: target for Java probe tests around overload resolution, argument typing, or return-site handling.
- Study note: 20-second sleep again creates an attach window.
