# Research: sources/lttng-tools/m4/ae_check_sdt_works.m4

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/m4/ae_check_sdt_works.m4`
Autoconf macro probing whether SystemTap SDT probes compile on the target toolchain. It uses `AC_COMPILE_IFELSE` with `SDT_USE_VARIADIC` and a `STAP_PROBEV` invocation, caching the result in `lttng_cv_sdt_works` and branching to success/failure actions. Integration role is configure-time gating of SDT-based features. Risk is probe conservatism: it only verifies compilation, not runtime correctness or linker/runtime support.
