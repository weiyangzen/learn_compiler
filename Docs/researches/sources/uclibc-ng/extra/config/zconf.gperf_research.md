# Research: sources/uclibc-ng/extra/config/zconf.gperf

## Purpose
This gperf specification defines the reserved-word table for the Kconfig lexer/parser. It maps textual Kconfig keywords to parser token IDs, keyword flags, and optional symbol types.

## Important APIs/Data Structures
The generated output provides `kconf_id_hash`, `kconf_id_lookup`, `and kconf_id_strings. It operates on struct kconf_id`, `which is declared elsewhere and carries fields such as keyword name offset`, `token`, `flags`, `and stype`.

Keyword flags distinguish command-position words from parameter-position words and option names. Examples include `TF_COMMAND for top-level grammar commands`, `TF_PARAM for words such as on in depends on`, `and TF_OPTION for option modules`, `option defconfig_list`, `and option env`.

## Control Flow
The lexer calls `kconf_id_lookup(yytext, yyleng)` in command and parameter states. If the found entry has a compatible flag, the lexer returns the mapped token and stores the `struct kconf_id` pointer in `zconflval.id`; otherwise it treats the text as an ordinary `T_WORD`.

Type-like keywords are mapped through a shared token plus `stype: tristate`, `bool`, `boolean`, `int`, `hex`, `and string return T_TYPE; def_bool and def_tristate return T_DEFAULT` with an implied type.

## Dependencies
This file depends on token names from `zconf.y`, flag/type definitions from `lkc.h`, and gperf generation into `zconf.hash.c` or the shipped hash source. It is included into the parser build so the generated lookup table can see token constants.

## Integration Points
`zconf.l` uses the generated lookup table to classify input. `zconf.y` consumes the resulting tokens and reads `id->stype` and `id->token` when applying types and options. The make rules for the config toolchain tie this specification to the shipped `zconf.hash.c_shipped` artifact.

## Risks
Parser and lexer behavior depends on this table staying synchronized with token definitions and grammar rules. Adding a keyword without the right flags can make it unrecognized in command or parameter context. Renaming tokens in the grammar requires regenerating and validating the gperf output.

## Test/Build Signals
Build signals include successful generation or use of `zconf.hash.c and a parser that recognizes all listed Kconfig statements. Runtime signals include correct parsing of type declarations`, `depends on`, `source/menu/choice blocks`, `and symbol options such as modules`, `defconfig_list`, `and env`.
