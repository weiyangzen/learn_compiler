# Research: sources/mold/test/z-dynamic-undefined-weak2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-dynamic-undefined-weak2.sh`
Purpose: tests `-z dynamic-undefined-weak` on non-PIE code referencing weak undefined data by address. Important symbols/config: program prints `&foo`; if link succeeds it should be `(nil)`, otherwise error should suggest recompiling with `-fPIE`/`-fPIC`. Dependencies/integration: target/toolchain dependent edge case. Risks/study notes: acknowledges variability by accepting either correct runtime or expected link failure.
