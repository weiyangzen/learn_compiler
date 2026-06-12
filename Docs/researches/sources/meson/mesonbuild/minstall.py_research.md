# Research: sources/meson/mesonbuild/minstall.py

## purpose

`minstall.py` implements `meson install`. It optionally rebuilds the project, loads serialized install data, copies targets/data/headers/man pages/subdirectories, creates symlinks and empty directories, adjusts permissions/ownership/rpaths, strips binaries, runs install scripts, logs installed files, and supports dry-run, filtering, DESTDIR, quiet, and privilege escalation paths.

## important APIs/data structures

- `add_arguments(parser)` defines install CLI switches.
- `DirMaker` tracks created directories and logs them in reverse removal order.
- File helpers include `load_install_data`, `is_executable`, `set_chown`, `set_chmod`, `sanitize_permissions`, `set_mode`, `get_destdir_path`, and `check_for_stampfile`.
- `Installer` encapsulates install state and side-effect wrappers that honor `dry_run`.
- `Installer.do_install(datafilename)` is the main install pipeline.
- `rebuild_all(wd, backend)` rebuilds ninja projects before install.
- `run(opts)` is the command entry point.

## control flow

`run()` checks for `meson-private/install.dat`, rebuilds unless `--no-rebuild`, changes into the build directory, opens `meson-logs/install-log.txt`, and calls `Installer.do_install()` optionally under `cProfile`. `do_install()` loads install data, resolves `DESTDIR`, applies install umask, then performs installation in this order: subdirectories, targets, headers, man pages, empty directories, data files, symlinks, SELinux restoration, and custom install scripts. Copy operations create parents through `DirMaker`, preserve newer files under `--only-changed`, warn about symlink-following defaults, log paths, and set modes. Target installation handles AIX archive naming, optional missing import libraries, Rust stamp files, stripping, Emscripten `.wasm` sidecars, rpath fixing, and directory targets. Permission failures can prompt for `sudo`, `doas`, `run0`, or `pkexec` in interactive non-DESTDIR Unix sessions.

## dependencies

The installer depends on Meson `build`, `tooldetect`, backend `InstallData`, `OptionKey`, platform/path/process helpers from `mesonlib`, `depfixer`, `destdir_join`, and `run_exe`. It also uses `selectors` for privilege prompts, `glob`, `shutil`, `subprocess`, `errno`, `re`, and filesystem APIs.

## integration points

Serialized `install.dat` is produced by Meson backends and contains targets, headers, man pages, data files, subdirs, symlinks, scripts, install tags, subproject names, install modes, prefix, strip binary, rpath data, and Meson introspection commands. The installer updates `DESTDIR` for scripts and exposes `MESON_INSTALL_*` and `MESON_INSTALL_DESTDIR_*` variables. It logs installed files for uninstall tooling and user inspection.

## risks

This module has broad filesystem side effects. Dry-run support depends on all operations going through `Installer` wrappers. `only_changed` compares mtimes and can preserve stale content if clocks are skewed. Symlink behavior is in transition and currently defaults to following some symlinks with a warning. Privilege escalation re-execs the current Python/main file and is sensitive to `main_file`. Rpath fixing and stripping happen after copying; failures can leave partially installed files.

## test/build signals

Tests should cover dry-run, DESTDIR absolute/relative handling, skip-subprojects and tag filters, directory copy excludes, symlink creation/fallback, permission and owner/group modes, umask preservation, target stripping, rpath fixing, Emscripten sidecars, Rust stampfile resolution, custom install script env, SELinux no-op/failure paths, rebuild privilege dropping, and install log content. Build signals are the install log, copied filesystem tree, script exit codes, and rebuild return code.
