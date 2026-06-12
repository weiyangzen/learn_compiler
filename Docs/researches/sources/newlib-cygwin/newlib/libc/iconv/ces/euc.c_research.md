# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/euc.c

## Purpose

`euc.c` implements CES converters for EUC-JP, EUC-KR, and EUC-TW. It composes each EUC encoding from component CCS tables plus ASCII handling, applying EUC prefixes and high-bit transformations.

## Important APIs and Data Structures

- `euc_cs_desc_t` describes one component character set with `csname`, `prefix`, data byte count, prefix byte count, and `touchmsb`.
- `euc_data_t` stores the selected EUC type, `mb_cur_max`, descriptor array, and initialized table-converter state for up to `MAX_CS_NUM` component sets.
- Descriptor arrays include `euc_jp_cs_desc`, `euc_tw_cs_desc`, and `euc_kr_cs_desc`.
- Exported handler tables are `_iconv_to_ucs_ces_handlers_euc` and `_iconv_from_ucs_ces_handlers_euc`.

## Control Flow

Initialization selects the EUC variant by encoding name, sets maximum byte length, and initializes the generic table converter for each component CCS. From-UCS conversion sends ASCII directly to the ASCII handler, then tries each component table, adds any required prefix, and sets high bits when `touchmsb` is true. To-UCS conversion handles ASCII first, checks prefixed component sets, strips prefixes and high bits as needed, and delegates the normalized bytes to the table converter; if no prefix matches, it processes the primary CS1 component.

## Dependencies

The file includes `cesbi.h`, `_ansi.h`, `reent.h`, `newlib.h`, `string.h`, `stdlib.h`, `limits.h`, `sys/types.h`, `../lib/local.h`, `../lib/ucsconv.h`, `../lib/encnames.h`, and `../ccs/ccsnames.h`. It depends directly on table CES and US-ASCII CES handlers, which `cesdeps.h` enables.

## Integration Points

The generated CES registry routes EUC encoding names to these handlers. Component CCS names such as JIS X0208, JIS X0201, CNS11643 planes, and KSX1001 are resolved through the table converter and CCS registry or external CCS loading.

## Risks

The from-UCS initializer checks `if (data->data == NULL)` instead of the indexed slot, which looks suspicious because the array address itself will not be NULL. Error cleanup also calls the table close handler on the aggregate `euc_data_t` rather than closing already initialized component states. Prefix matching assumes enough bytes are available before `memcmp`, so short input around prefixed forms is a sensitive path. The returned byte count in the from-UCS success path adds `res + d->desc[i].bytes`, which may overcount when a prefix is present.

## Test and Build Signals

Tests should cover EUC-JP primary JIS X0208, kana prefix `0x8e`, JIS X0212 prefix `0x8f`, EUC-KR two-byte characters, EUC-TW plane prefixes, ASCII passthrough, insufficient input, insufficient output space, and invalid high-bit combinations. Build success requires table and ASCII handlers to be linked with EUC.
