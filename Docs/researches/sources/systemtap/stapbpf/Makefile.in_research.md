# Research: sources/systemtap/stapbpf/Makefile.in

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/Makefile.in`
- Purpose: generated Automake output for the `stapbpf` subdir build.
- Important symbols/config:
  - Expands configure-time conditionals such as `@HAVE_BPF_DECLS_TRUE@` and `@Werror_TRUE@`.
  - Materializes object naming for shared sources (`../stapbpf-staputil.o`, `../staprun/stapbpf-start_cmd.o`).
  - Carries install rules for binary/manpage and the root-only `install-exec-hook`.
  - Preserves the `git_version.stamp` regeneration hook and disables built-in make rules with `.NOEXPORT`/pattern overrides.
- Dependencies:
  - Generated from `Makefile.am` plus `configure` substitutions and Automake scaffolding.
- Integration role:
  - Concrete build script consumed by `make` in configured trees.
- Risks:
  - Manual edits are non-authoritative and will be overwritten by regeneration.
- Study notes:
  - Use this to inspect final object paths/rules after configure, but change `Makefile.am` for real source edits.
