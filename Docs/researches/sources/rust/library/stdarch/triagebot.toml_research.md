# Research: sources/rust/library/stdarch/triagebot.toml

## Purpose
Configures triagebot behavior for stdarch issues and pull requests, including assignment owners, ping groups, aliases, and issue-link handling.

## Important APIs/data structures
Key TOML sections are `[assign]`, `[assign.owners]`, several `[ping.*]` groups, and `[issue-links]`. Owners map `"*"` to stdarch maintainers. Ping entries define canned messages for Windows, Arm, RISC-V, Fuchsia, and Apple platform groups.

## Control flow
No code executes locally. Triagebot reads matching sections when users invoke assignment or ping commands and emits configured messages.

## Dependencies
Depends on triagebot's schema and the referenced GitHub handles and notification-group documentation.

## Integration points
Integrates with rust-lang issue triage, platform-specific notification groups, and subtree commit-link handling.

## Risks
Outdated aliases or owners can misroute reviews. `check-commits = false` changes issue-link behavior to avoid accidental closures from subtree commits.

## Test/build signals
No Cargo signal. Practical validation comes from triagebot accepting the TOML and responding correctly on GitHub.
