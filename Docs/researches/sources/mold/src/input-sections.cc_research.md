# Research: sources/mold/src/input-sections.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/input-sections.cc`

- Purpose: implements `InputSection` and `MergeableSection` mechanics: compressed-section handling, relocation policy checks, section copying/relocation application, undefined-symbol diagnostics, CIE equality, and mergeable-fragment splitting.
- Important symbols/configuration:
  - `InputSection` constructor captures section name/contents, computes `sh_size`/alignment, and eagerly uncompresses REL-type inputs (plus SH4 special case) because addends live in section contents.
  - `uncompress()` / `copy_contents_to()` support `ELFCOMPRESS_ZLIB` and `ELFCOMPRESS_ZSTD`.
  - relocation policy helpers `scan_pcrel`, `scan_absrel`, `scan_tlsdesc`, `check_tlsle` encode action-table decisions (`ERROR`, `COPYREL`, `PLT`, `CPLT`) based on output mode and symbol kind.
  - `write_to()` copies raw or relaxed section bytes, then applies alloc/nonalloc relocations.
  - `record_undef_error()` aggregates unresolved-symbol diagnostics with source/function context.
  - `MergeableSection::split_contents()` tokenizes SHF_MERGE sections into null-terminated string fragments or fixed-size records, then hashes them; `resolve_contents()` interns them into the parent merged section.
- Dependencies: `mold.h`, `zlib.h`, `zstd.h`, sanitizer helper `msan_unpoison`, relocation/addend helpers.
- Integration role: bridges raw input-section bytes to relocatable, optimizable units used by GC/ICF and output writing.
- Risks:
  - decompression and merge splitting fail hard on malformed inputs;
  - relocation policy tables centralize important PIC/TLS behavior, so mistakes here have broad consequences;
  - RISC-V/LoongArch relaxed-copy path depends on correct `RelocDelta` bookkeeping.
- Study notes: this file is where mold’s section model starts to diverge from “copy bytes as-is”.
