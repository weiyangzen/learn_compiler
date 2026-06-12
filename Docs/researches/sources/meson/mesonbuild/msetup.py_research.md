# Research: sources/meson/mesonbuild/msetup.py

## Purpose

This file implements `meson setup`, the command that validates source/build directories, creates or reconfigures build directories, runs the interpreter, generates backend files, writes coredata/introspection metadata, and handles setup variants such as wipe, reconfigure, clearcache, profiling, and Visual Studio Lite generation.

## Important APIs/Data Structures

- `add_arguments()`: registers setup CLI arguments and built-in project options.
- `MesonApp`: command implementation object responsible for directory validation and build generation.
- `validate_core_dirs()` / `validate_dirs()`: source/build directory inference and safety checks.
- `generate()` / `_generate()`: environment setup, locking, interpreter execution, backend generation, metadata persistence, and error recovery.
- `check_unused_options()`: validates command-line options against known and pending option stores.
- `finalize_postconf_hooks()`: collects dependency variable names, module post-configuration hooks, development environment, and build definition files.
- `run_genvslite_setup()`: orchestrates multiple Ninja setups plus a thin Visual Studio solution setup.
- `run()`: public entry point for parsed options or argv-style lists.

## Control Flow

CLI parsing populates setup options and command-line project options. `MesonApp.__init__()` validates directories and, for `--wipe`, preserves command-line/config files, deletes build directory contents without deleting the directory itself, restores preserved files, and recreates VCS ignore files.

`validate_core_dirs()` infers missing source/build arguments, canonicalizes paths, creates missing directories, rejects identical source/build dirs, and identifies which directory contains `meson.build`. `validate_dirs()` rejects build directories that are parents of the source, initializes ignore files for empty build dirs, handles existing valid builds by exiting or dispatching to configure, and rejects invalid wipe targets.

`generate()` constructs an `Environment`, initializes logging, optionally clears cached coredata, and enters a directory lock before calling `_generate()`. `_generate()` merges previous command-line options, logs build metadata, creates `Build` and `Interpreter`, runs the interpreter, dumps coredata before backend files, finalizes hooks, checks unused options, runs backend generation, saves `build.dat`, writes command-line files, generates introspection, writes `meson-info`, runs postconf scripts, emits final warnings, and writes profiling artifacts when requested. On failure after coredata dump, it restores or removes the coredata file before re-raising.

## Dependencies

The module depends on Meson's build, command-line, coredata, environment, interpreter, introspection, logging, option, and filesystem utility layers. It also uses standard `argparse`, `tempfile`, `shutil`, `glob`, `json`, `platform`, `profile`, and path/date/time modules.

## Integration Points

This is the front door for configuring Meson projects. It coordinates with `mconf` for option-only invocations on already configured builds, `mintro` for introspection files, backend generation, module `postconf_hook()` methods, command-line persistence, coredata option storage, and Visual Studio Lite multi-build setup.

## Risks

Directory inference and wipe behavior are high-risk because they manipulate filesystem contents. The code carefully avoids deleting the build directory itself, but incorrect path validation would be severe. Coredata is written late and restored on failures to keep regeneration state coherent. Existing-build behavior uses `SystemExit`, so callers must expect non-local exit. Unknown option validation intentionally accepts pending subproject options; changes there can break legitimate reconfiguration flows.

## Test/Build Signals

Signals include setup tests for empty build dirs, source/build argument ordering, invalid same-directory and parent-directory cases, existing configured dirs, wipe restoration, reconfigure, clearcache, unknown option errors, backend generation, introspection file creation, postconf script execution, profile artifact generation, and `--genvslite` multi-build orchestration.
