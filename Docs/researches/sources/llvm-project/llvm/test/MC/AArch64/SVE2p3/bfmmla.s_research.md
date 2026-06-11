# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/bfmmla.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/bfmmla.s`
- Purpose: encoding/disassembly test for `bfmmla` under `sve-b16mm`.
- Important symbols/configuration: checks several register numbers plus a `movprfx`-preceded form; missing-feature path must say `instruction requires: sve-b16mm`.
- Dependencies/integration: validates encoder, decoder, objdump pretty-printing, and byte-for-byte re-encoding round-trip.
- Risks/study notes: only half-precision form is covered, matching the diagnostics file; useful to compare with other SVE matrix instructions that also use `movprfx` compatibility rules.
