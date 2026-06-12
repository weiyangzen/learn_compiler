# Research: sources/uclibc-ng/extra/config/confdata.c

## Purpose

`sources/uclibc-ng/extra/config/confdata.c` is the Kconfig file I/O and generated configuration output.

## Important APIs and Data Structures

`conf_read_simple`, `conf_read`, `conf_write_defconfig`, `conf_write`, `conf_split_config`, `conf_write_autoconf`, `printer callbacks`, `change-count callbacks`, `and conf_set_all_new_symbols`

## Control Flow

reads `.config`/defconfig values into symbols, validates and normalizes them, writes full or minimal configs, splits include/config marker files, emits auto.conf/tristate/autoconf.h, tracks unsaved changes, and assigns defaults or random values for new symbols

## Dependencies

depends on symbol/menu/expression APIs from `lkc.h`, `filesystem operations`, `environment variables KCONFIG_CONFIG`, `KCONFIG_AUTOCONFIG`, `KCONFIG_AUTOHEADER`, `KCONFIG_TRISTATE`, `KCONFIG_PROBABILITY`, and standard C I/O

## Integration Points

is shared by `conf`, `gconf`, and other frontends so every configuration UI uses the same persistence and generated-header semantics

## Risks

atomic write/rename ordering, escaping, and directory creation are critical; mistakes can corrupt `.config`, produce stale `auto.conf`, or misrepresent string/hex/tristate values

## Test and Build Signals

`make silentoldconfig`, `make savedefconfig`, `make randconfig`, `generated include/generated/autoconf.h`, `and include/config/auto.conf.cmd` dependency files validate this layer
