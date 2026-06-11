# Research: sources/pkg-config/glib/glib/grand.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/grand.c`
Implements GLib’s PRNG using Mersenne Twister, with both per-instance `GRand` and globally locked `g_random_*` APIs. Important configuration is `G_RANDOM_VERSION`, which switches between legacy 2.0 and newer 2.2 seeding/range-generation behavior; seeding comes from `/dev/urandom` when available or time/pid fallbacks otherwise, and `g_rand_int_range()` contains version-specific distribution logic to avoid modulo bias. Dependencies include environment lookup, time/process APIs, threading locks, and GLib memory helpers. Risks/study notes: this is deterministic for a given seed/version but not cryptographically secure, and reproducibility depends on the version selector as much as on the seed.
