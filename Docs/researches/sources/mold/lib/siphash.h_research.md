# Research: sources/mold/lib/siphash.h

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/siphash.h`
- Purpose: header-only SipHash implementation template supporting 64-bit or 128-bit outputs and different round counts.
- Important symbols: `SipHashTmpl<C_ROUNDS,D_ROUNDS,OUTLEN>`, typedefs `SipHash`, `SipHash128`, `SipHash13`, `SipHash13_128`.
- Dependencies/integration: standalone implementation with endian-safe read/write; no namespace wrapper in this file.
- Risks/study notes: not marked `#pragma once`; state uses `uint8_t sum`, so message length tracked mod 256, which matches SipHash’s final block length encoding but is worth verifying when studying large-message behavior.
