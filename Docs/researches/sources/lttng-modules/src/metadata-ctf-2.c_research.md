# Research: sources/lttng-modules/src/metadata-ctf-2.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/metadata-ctf-2.c`
Serializes metadata as CTF 2 JSON text sequences (RFC 7464 framing with RS + newline). It converts LTTng’s internal type system into field-class JSON fragments and emits preamble, aliases, trace class, clock class, data stream class, and event record class fragments.

Important symbols:
`struct fc_ctx` tracks current structure fields and previous field for relative locations.
`write_fc()` is the main type-to-field-class dispatcher.
`write_field_loc()` validates relative field references for sequence lengths and variant selectors.
`write_fc_alias_fragments()` emits reusable aliases such as `u32-erc-id`, `u64-ts`, `er-header-*`, `pkt-ctx`, `pkt-header`.
`write_clk_offset()` normalizes a possibly negative cycle offset into `{seconds, cycles}` per CTF 2 rules.

Dependencies and integration:
Depends on `lttng_kernel_mj_gen_*` JSON generators and on enum descriptors having `sorted_entries`, which `lttng_syscall_tables_init()` also prepares for syscall descriptors elsewhere. Pulls session UUID, trace clock info, UTS namespace, and DMI UUID.

Risks/study notes:
This code is schema-sensitive: variant selectors and dynamic-length arrays must resolve to sibling fields, or it errors. Alignment units differ from the CTF 1.8 emitter: here properties like `alignment` and `minimum-alignment` are explicit JSON values. The CTF 2 emitter is new (`2025` copyright), so compatibility with older readers is an external concern, not handled here.
