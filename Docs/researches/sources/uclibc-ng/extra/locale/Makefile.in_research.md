# Research: sources/uclibc-ng/extra/locale/Makefile.in

## Purpose
This file defines the uClibc locale data generation pipeline. It compiles host-side generator tools, creates locale tables and collation data, emits `locale_data.c`, installs the generated public locale data header, and cleans generated artifacts.

## Important APIs/Data Structures
Key variables are `locale_DIR`, `locale_OUT`, `locale_HOBJ`, `locale_SRC`, `locale_OBJ`, `locale_headers-y`, `DEPH-*`, `and BUILD_CFLAGS-*. Generated artifacts include codesets.txt`, `locales.txt`, `c8tables.h`, `wctables.h`, `locale_tables.h`, `locale_collate.h`, `lt_defines.h`, `locale_data.c`, `uClibc_locale_data.h`, `and include/bits/uClibc_locale_data.h`.

## Control Flow
Host tools `gen_collate`, `gen_ldc`, `gen_locale`, `gen_wc8bit`, `and gen_wctype are built first. codesets.txt is created from charmaps or requires manual creation when iconv headers are absent. locales.txt is copied from LOCALES or synthesized for minimal locale builds. gen_wc8bit emits 8-bit ctype tables`, `gen_wctype emits wide ctype tables`, `gen_locale emits common category tables`, `gen_collate emits collation tables`, `and gen_ldc folds everything into locale_data.c`.

## Dependencies
The rules depend on generated config headers, uClibc ctype headers, local generator sources, locale input files, charmaps, collation files, `LOCALES`, and host system locale/iconv support. The rule set is marked `.NOTPARALLEL`, reflecting ordering sensitivity across generated files.

## Integration Points
When `UCLIBC_HAS_LOCALE=y`, `locale_data.o is added to libc object lists and include/bits/uClibc_locale_data.h is generated for consumers. The final header filters internal WANT_ sections using awk. Clean integration is through objclean-y += CLEAN_extra/locale`.

## Risks
The generation pipeline depends on host locale availability, host `nl_langinfo` behavior, and file generation in `locale_OUT`. Several generator programs write directly to output files and comments note limited `top_builddir` support. Parallel execution is disabled because outputs depend on earlier generated headers and generated text files.

## Test/Build Signals
Strong signals include successful host compilation of all generators, nonempty `codesets.txt/locales.txt`, `generated c8tables.h`, `wctables.h`, `locale_tables.h`, `locale_collate.h`, `lt_defines.h`, `locale_data.c`, `and final include/bits/uClibc_locale_data.h`. Minimal-locale and full-locale configurations exercise different branches.
