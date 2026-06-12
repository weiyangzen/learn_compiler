# Research: sources/rust/src/bootstrap/src/core/build_steps/setup.rs

## Purpose
This file implements first-time developer setup for `x.py setup`. It chooses a bootstrap profile, writes initial `bootstrap.toml`, optionally links a stage1 rustup toolchain, installs a pre-push hook, and creates editor/LSP configuration files.

## Important APIs/Data Structures
- `Profile` enumerates `Compiler`, `Library`, `Tools`, `Dist`, and `None`, with parsing, display, purpose text, and default include path generation.
- `setup` and `setup_config_toml` print next commands and create `bootstrap.toml`.
- `Link`, `Hook`, and `Editor` are setup `Step` types exposed as aliases.
- `interactive_path`, `prompt_user`, and `PromptResult` implement terminal prompting.
- `EditorKind` models Emacs, Helix, Vim, VS Code, and Zed settings templates, paths, backup extension, and historical hashes.
- `PARSED_HASHES` loads `setup/hashes.json` and maps Vim to the VS Code hash list because they share a template.

## Control Flow
`Profile::make_run` refuses to overwrite an existing config unless the user confirms, then parses an explicit profile or prompts interactively and ensures that profile. `setup` prints profile-specific next commands and writes `bootstrap.toml` unless the profile is `None`. `Link` checks for rustup, computes `build/<host>/stage1`, creates placeholder directories/files as needed, and links it as `stage1` if it is not already linked. `Hook` prompts before hard-linking `src/etc/pre-push.sh` into Git hooks. `Editor` prompts for an editor, compares existing settings file hashes against the latest and historical templates, prompts to create/update/preview, backs up user-modified files, and writes the template.

## Dependencies
The module depends on `Config`, bootstrap builder step APIs, `CONFIG_CHANGE_HISTORY`, command helpers, Git helper commands, SHA-256 hashing, serde JSON, editor templates under `src/etc`, and `setup/hashes.json`.

## Integration Points
It integrates with the `setup` subcommand and aliases `compiler`, `library`, `tools`, `dist`, `none`, `link`, `hook`, and `editor`. It writes the configured bootstrap config path, uses profile defaults under `src/bootstrap/defaults`, interacts with rustup toolchains, Git hooks, and editor-specific project settings folders.

## Risks
Setup is interactive and can overwrite existing configuration or editor settings after confirmation, so hash detection and backups are important. `stage_dir_exists` creates the stage directory while probing, which is intentional but can leave placeholders. Hook installation avoids overwriting an existing hook, but uses hard links and can fail on filesystems that do not support them. Editor hash lists must be updated whenever templates change or users will receive stale/misleading update prompts.

## Test/Build Signals
Signals include `x setup <profile>`, `x setup link`, `x setup hook`, and `x setup editor`. The local unit test in `setup/tests.rs` verifies template hashes against `setup/hashes.json`. Runtime command output, generated `bootstrap.toml`, rustup toolchain list, `.git/hooks/pre-push`, and editor settings files are the observable results.
