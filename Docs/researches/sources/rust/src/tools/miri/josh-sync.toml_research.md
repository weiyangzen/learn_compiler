# Research: sources/rust/src/tools/miri/josh-sync.toml

## Purpose

This tiny configuration records how the Miri subtree is synchronized with a standalone `miri` repository through Josh filtering. It identifies the source repository and the filter that maps Rust's `src/tools/miri` subtree into the target checkout.

## Important APIs/Data Structures

- `repo = "miri"` names the synchronization target.
- `filter = ":rev(...:prefix=src/tools/miri):/src/tools/miri"` pins a revision and extracts the subtree at `src/tools/miri`.

## Control Flow

There is no runtime control flow. Josh tooling reads this TOML, applies the revision/prefix filter, and maps the selected source tree into or out of the Miri repo view.

## Dependencies

The file depends on external Josh sync tooling understanding `repo` and `filter` keys. It also depends on the pinned revision existing in the upstream history.

## Integration Points

This integrates Rust's monorepo copy of Miri with the standalone Miri repository. It is a maintenance boundary marker rather than code consumed by Miri binaries.

## Risks

An incorrect revision or filter can sync the wrong subtree or omit files. Since the config is intentionally compact, changes should be reviewed with sync tooling output rather than inferred from the file alone.

## Test/Build Signals

No Rust build test consumes this file. The relevant signal is a successful Josh sync/diff where only expected Miri subtree changes appear.
