# Research: sources/pkg-config/glib/glib/gvariant-core.c

Source group: `group-007626-c5d6a96fc4d1`
Grouped report: `Docs/researches/groups/group-007626-c5d6a96fc4d1_research.md`

## `sources/pkg-config/glib/glib/gvariant-core.c`
- Purpose: owns the private `GVariant` object layout and the thread-safe primitives that manage its lifecycle, serialised/tree representations, locking, floating refs, and child access.
- Important symbols/configuration: `struct _GVariant` with `type_info`, cached `size`, union of `serialised` (`GBytes`, data pointer) vs `tree` (`children`, count), `state` bitfield (`STATE_LOCKED`, `STATE_SERIALISED`, `STATE_TRUSTED`, `STATE_FLOATING`), and atomic `ref_count`. Core helpers include `g_variant_lock/unlock`, `g_variant_ensure_size`, `g_variant_ensure_serialised`, `g_variant_fill_gvs`, `g_variant_serialise`, and constructors from bytes/children.
- Dependencies: `gvariant-serialiser.h` and type-info layer drive size calculation, child extraction, normal-form checks, and actual byte layout; threading depends on `g_bit_lock` and atomic ops; storage ownership depends on `GBytes`, `g_slice`, `g_malloc`, `g_free`.
- Integration role: this is the narrow trusted core beneath the wider public GVariant API. Other files can manipulate variants through functions, but direct structure access is intentionally confined here for thread-safety and representation invariants.
- Risks: representation transitions are subtle: tree-form can become serialised lazily, so code touching children must hold the lock; `g_variant_take_ref()` uses atomic bit clearing rather than full locking and comments note odd races with simultaneous `g_variant_ref_sink()`; untrusted serialised data can propagate until explicitly normal-form-checked.
- Study notes: understand the two representations first, then trace lazy operations: `g_variant_get_size()` only computes size, `g_variant_get_data()` forces serialisation, `g_variant_get_child_value()` can either ref an existing child or slice from serialised bytes. The large comment block is effectively the design doc.
