# Research: sources/rust/triagebot.toml

## Purpose

`sources/rust/triagebot.toml` is TOML configuration for repository automation configuration.

## Important APIs and Data Structures

- configuration key/record: `[relabel]`
- configuration key/record: `allow-unauthenticated = [`
- configuration key/record: `[relabel.to-stable]`
- configuration key/record: `add-labels = ["regression-from-stable-to-stable"]`
- configuration key/record: `rem-labels = ["regression-from-stable-to-beta", "regression-from-stable-to-nightly"]`
- configuration key/record: `[relabel.to-beta]`
- configuration key/record: `add-labels = ["regression-from-stable-to-beta"]`
- configuration key/record: `rem-labels = ["regression-from-stable-to-stable", "regression-from-stable-to-nightly"]`
- configuration key/record: `[review-submitted]`
- configuration key/record: `reviewed_label = "S-waiting-on-author"`

## Control Flow

- The owning tool reads this TOML declaratively and applies tables/keys to automation or lint behavior.

## Dependencies

- Dependencies are the parser and owning automation/tooling implied by the file format and path.

## Integration Points

- Located at `sources/rust`, making it part of the repository automation/build surface for `repository automation configuration`.
- Integrates through the file name and format conventions expected by Cargo, GitHub Actions, typos/cspell, rustfmt, triagebot, or bootstrap tooling.
- Changes here should be reviewed with the consuming command or CI workflow rather than as isolated text edits.

## Risks

- Configuration changes can silently alter CI coverage, dependency resolution, spelling allowances, or bootstrap behavior.
- Because this report is limited to the listed file, cross-file contracts must be validated by the owning tool rather than inferred here.

## Test and Build Signals

- Validate with the owning tool: Cargo for manifests/locks, GitHub Actions syntax for workflows, JSON/TOML parsers for config, or bootstrap invocation for `x` scripts.
- A useful low-cost signal is that the file parses successfully and preserves the key records listed above.
