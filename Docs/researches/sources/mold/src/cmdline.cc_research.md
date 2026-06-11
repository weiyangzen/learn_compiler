# Research: sources/mold/src/cmdline.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/cmdline.cc`
- Purpose: top-level non-positional command-line parser for mold, plus response-file expansion and assorted option/value parsers.
- Important symbols: `helpmsg`, `read_response_file`, `expand_response_files`, `parse_hex`, `parse_number`, `parse_hex_build_id`, `parse_package_metadata`, `read_retain_symbols_file`, `parse_section_order`, `parse_defsym_value`, `returns_etxtbsy`, `parse_nonpositional_args`.
- Dependencies/config: includes filesystem, regex, random, uname/unistd portability shims, and `Context<E>`/`ctx.arg`; option parsing is architecture-sensitive via traits like `is_riscv<E>`, `is_sparc<E>`, `is_x86_64<E>`.
- Integration role: centralizes defaults, GNU-compat aliases, ignored options, validation, and arch-specific policy. It normalizes flags into `ctx.arg`, loads version scripts/dynamic lists, marks GC roots, decides output overwrite strategy, and returns remaining positional inputs.
- Risks: extremely stateful and order-sensitive; many options are accepted as no-ops for compatibility, which can hide unsupported behavior; several validations are late and fatal (`--section-start` vs `--section-order`, arch-specific relocation-policy flags, malformed response/build-id/package strings).
- Study notes: key defaults are easy to miss here: RISC-V/LoongArch discard locals by default, `--section-order` implies separate loadable segments and disables RELRO unless overridden, and `apply_dynamic_relocs` is disabled by default on SPARC and RISC-V for ABI/runtime reasons.
