# Research: sources/llvm-project/llvm/test/MC/Mips/macro-la-pic.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-la-pic.s`
- Purpose: PIC-mode `la` expansion coverage across O32, N32, and XGOT variants.
- Key config: `.option pic2`; runs with/without `-mattr=+xgot`; comments note N64 is intentionally unsupported because `la` is not converted to `dla`.
- Important symbols: `%got`, `%got_hi/%got_lo`, `%got_disp`, `%call16`, `%call_hi/%call_lo`, `$gp`, special handling for `$25`, local labels `1f/2f`, and local/global symbols.
- Integration role: validates GOT/call relocation selection and register-allocation behavior under PIC, including base-register addition and `$25` call-target conventions.
- Risks/study notes: XGOT vs non-XGOT relocation forms diverge materially; comments record a known FIXME for N32+XGOT local-label handling.
