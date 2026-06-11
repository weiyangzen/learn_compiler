# Research: sources/lttng-modules/include/lttng/utils.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/utils.h`
Tiny utility for hashing event names into a fixed-size hash table. `utils_borrow_hash_table_bucket()` computes `jhash(name, strlen(name), 0)` and masks with `hash_table_size - 1`.
Dependencies are `linux/jhash.h`, `linux/string.h`, and `linux/types.h`. The obvious risk is the power-of-two assumption on `hash_table_size`; the code uses bit-masking rather than modulo and does not validate the input.
