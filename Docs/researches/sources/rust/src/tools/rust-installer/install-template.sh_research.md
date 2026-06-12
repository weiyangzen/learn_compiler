# Research: sources/rust/src/tools/rust-installer/install-template.sh

## Purpose

Template for generated installer and uninstaller scripts. `Scripter` replaces placeholders with product, manifest, success-message, legacy-manifest, and installer-version values.

## Important APIs and Data Structures

Important shell functions include logging/error helpers, option parsers (`valopt`, `opt`, `flag`, `validate_opt`), path helpers, `uninstall_legacy`, `uninstall_components`, `install_components`, `maybe_configure_ld`, `maybe_backup_path`, `install_uninstaller`, and `do_preflight_sanity_checks`. State is carried in `CFG_*`, `TEMPLATE_*`, `LOGFILE`, and `RETVAL` variables.

## Control Flow

At runtime the script validates commands and arguments, expands destination directory variables, reads the component list, filters selected components with `--components` or `--without`, checks install destination writability, initializes logs, uninstalls matching existing components, exits for uninstall-only mode, writes installer metadata, installs an uninstaller copy, copies component files/directories according to `manifest.in`, optionally runs `ldconfig`, then prints the success message.

## Dependencies

Depends on POSIX-like shell tools (`mkdir`, `printf`, `cut`, `grep`, `uname`, `tr`, `sed`, `chmod`, `env`, `pwd`, `cp`, `rm`, `ldconfig` on Linux). It is embedded by `src/scripter.rs` and relies on component manifests produced by `src/generator.rs` or `src/combiner.rs`.

## Integration Points

Integrated into every generated package as `install.sh` and later copied into the manifest directory as `uninstall.sh`. It is the runtime contract consumed by the test fixtures and by Rust distribution installers.

## Risks

Risks include broad shell portability issues, heavy use of `eval`, path handling around `destdir`/`prefix`, destructive uninstall behavior from manifests, and platform-specific `ldconfig` behavior. The script also intentionally backs up existing paths by renaming them with `.old`.

## Test and Build Signals

The `test.sh` suite exercises install/uninstall, component filtering, overlays, docdir remapping, logs, failure handling, `CDPATH`, and combined installers. Generated scripts should also be checked with `--help` and a temporary-prefix install.
