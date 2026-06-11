# Research: sources/llvm-project/llvm/test/MC/ARM/crc32-thumb.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/crc32-thumb.s`
Purpose: verifies Thumbv8 CRC32/CRC32C instruction acceptance and exact encodings for `crc32{b,h,w}` and `crc32c{b,h,w}`. Important config is `-triple=thumbv8` vs `thumbv7` and `-mattr=-crc`; integration is ARM MC feature gating plus encoder coverage through `llvm-mc`/`FileCheck`; risk is brittleness to wording/encoding changes and no operand-variation coverage.
