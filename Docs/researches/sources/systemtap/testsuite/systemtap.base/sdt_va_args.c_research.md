# Research: sources/systemtap/testsuite/systemtap.base/sdt_va_args.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/sdt_va_args.c`
- Purpose/integration: variadic-SDT wrapper test; `STAP_PROBEV` is invoked with 0 through 12 payload arguments to validate arity dispatch.
- Key points/risks/study: `#define SDT_USE_VARIADIC` is the key configuration toggle and it depends entirely on `sys/sdt.h`; there is no runtime logic beyond probe emission, so the interesting part is preprocessor expansion limits and calling-convention coverage.
