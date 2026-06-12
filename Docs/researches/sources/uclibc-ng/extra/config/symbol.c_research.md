# Research: sources/uclibc-ng/extra/config/symbol.c

## Purpose
This file implements the Kconfig symbol model used by the uClibc configuration front end. It owns symbol lookup, current/default/user values, tristate coercion, visibility calculation, range validation, reverse dependencies from `select`, environment-backed defaults, and recursive dependency checking.

## Important APIs/Data Structures
The central data structures are `struct symbol`, `struct symbol_value`, `struct property`, `and expression trees from expr.c. Global built-ins include symbol_yes`, `symbol_mod`, `symbol_no`, `and symbol_empty; globals such as modules_sym`, `modules_val`, `sym_env_list`, `and sym_defconfig_list` connect symbol state to parser/config output.

Important APIs include `sym_init`, `sym_lookup`, `sym_find`, `sym_calc_value`, `sym_get_string_value`, `sym_set_tristate_value`, `sym_set_string_value`, `sym_re_search`, `sym_check_deps`, `prop_alloc`, `prop_get_symbol`, `and prop_get_type_name`. Internal helpers compute choice defaults, range properties, visibility, and dependency cycles.

## Control Flow
Initialization seeds the auto `UNAME_RELEASE` string symbol from `uname`. Parsing allocates symbols and properties, then `sym_calc_value` lazily computes each symbol by checking visibility, direct dependencies, reverse dependencies, user values, defaults, choices, and numeric ranges. Any change clears validity through `sym_clear_all_valid`, causing dependent values to be recalculated.

Choice handling runs through `sym_calc_choice`, `sym_choice_default`, `and set_all_choice_values`, `ensuring visible choice values follow the selected choice symbol. Dependency validation walks expressions with sym_check_expr_deps`, detects recursion via a stack of active symbols/properties, and prints file/line traces.

## Dependencies
The file depends on `lkc.h for Kconfig types`, `iteration macros`, `and declarations. It uses expression APIs such as expr_calc_value`, `expr_alloc_symbol`, `expr_simplify_unmet_dep`, `and expr_fprint`, `menu state via current_entry and menu_warn`, `and parser position from current_file/zconf_lineno`.

## Integration Points
`zconf.y` calls symbol/property APIs while reducing grammar rules. `confdata.c` uses string and tristate getters/setters when reading or writing `.config`. UI front ends use change flags, search, visibility, and value APIs to present configurable symbols. `util.c` and dependency output use `sym_env_list` and `sym_get_env_prop`.

## Risks
Value calculation is stateful and cache-driven; missing a validity clear can leave stale configuration values. Reverse dependencies can force symbols beyond direct dependencies, producing warnings rather than hard failures. Numeric range validation silently clamps to the nearest range endpoint. Fixed-size hashes and recursive dependency stack logic assume parser-created objects stay valid.

## Test/Build Signals
Successful parser/front-end builds exercise this file through the generated `zconf.tab.c` amalgamation, which includes `symbol.c`. Runtime signals include clean `conf_parse`, no recursive dependency errors, correct `.config` writes, valid search results from menuconfig-style UIs, and warnings for unmet `select` dependencies or undefined environment variables.
