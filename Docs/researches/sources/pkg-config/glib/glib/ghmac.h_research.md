# Research: sources/pkg-config/glib/glib/ghmac.h

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghmac.h`
Public header declaring opaque `GHmac` and the HMAC API introduced in 2.30. It ties HMAC to `GChecksumType` from `gchecksum.h` and exposes creation, copy/refcounting, incremental update, digest extraction, and one-shot helper functions. Integration role is the public cryptographic utility surface; study note: the closing semantics after `get_string`/`get_digest` are behavioral rather than type-enforced, so callers must follow the documented state model.
