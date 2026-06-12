# Research: sources/meson/mesonbuild/wrap/wrap.py

## Purpose
This module implements Meson's wrap resolver: parsing `.wrap` files, consulting WrapDB metadata, downloading archives or VCS repositories, applying patches and diffs, resolving nested subprojects, tracking provided dependencies/programs, enforcing WrapDB URL security, and caching downloaded source data.

## Important APIs/Data Structures
Important constants are `REQ_TIMEOUT`, `WHITELIST_SUBDOMAIN`, and `ALL_TYPES`. Network helpers include `patch_command()`, `ssl_truststore()`, `whitelist_wrapdb()`, `open_wrapdburl()`, `read_and_decompress()`, `get_releases_data()`, `get_releases()`, `update_wrap_file()`, and `parse_patch_url()`. Exceptions are `WrapException` and `WrapNotFoundException`. `PackageDefinition` stores wrap metadata, values, provided dependencies/programs, diff files, wrap hash, original filename, redirect state, package files directory, and extracted directory. `Resolver` owns source/subproject paths, cache location, wrap mode, netrc credentials, wrap dictionaries, WrapDB provided mappings, and resolution methods.

## Control Flow
`PackageDefinition.from_wrap_file()` parses the first `[wrap-*]` section, handles redirects, validates relative redirect and diff paths, records feature-use notices, parses `[provide]`, warns on deprecated WrapDB v1 patch URLs, and hashes the wrap file. `Resolver.__post_init__()` initializes paths and lookup tables, loads local wraps/directories, netrc credentials, and optional `wrapdb.json`. Resolution enters through `resolve()`, which locks the subprojects directory and calls `_resolve()`. `_resolve()` finds a local wrap or installs one from WrapDB, writes redirect wrappers when using nested wraps, determines the build method, validates existing build files, initializes git submodules, reuses cached extracted directories, downloads archives or VCS checkouts, applies patches/diffs, verifies the build file exists, and writes the wrap hash cache.

## Dependencies
The module uses standard libraries for HTTP, URL parsing, gzip, JSON, config parsing, hashing, temp files, subprocesses, path handling, netrc credentials, and filesystem operations. It depends on Meson logging, core data version, directory locking, subprocess utilities, `WrapMode`, feature tracking, and `mesonlib` helpers. External tools include `git`, `hg`, `svn`, `patch`, `sftp`, and optionally the `truststore` Python package.

## Integration Points
The resolver is called by subproject and dependency fallback code when Meson needs a source tree for `subproject()` or a provided dependency/program. `wraptool.py` shares WrapDB helpers for CLI operations. `msubprojects` uses compatible wrap metadata for update flows. `MESON_PACKAGE_CACHE_DIR` controls the cache root. `.wrap` files, `subprojects/packagefiles`, `subprojects/packagecache`, `wrapdb.json`, and `.meson-subproject-wrap-hash.txt` are on-disk integration surfaces.

## Risks
This is security-sensitive because it downloads and extracts remote data. WrapDB URLs are whitelisted and HTTPS-enforced, but non-WrapDB URLs can use general `urlopen`, sftp, ftp credential injection, and archive extraction. Hash verification is critical for archive integrity. Redirect, diff, and directory path validation prevents path traversal, but archive extraction behavior depends on Python/tarfile behavior. Resolver state is mutable (`self.wrap`, `self.dirname`, `self.directory`) and can be error-prone across nested calls. `nodownload` intentionally still allows git submodule initialization. Network retries use fixed backoff and can slow builds. Applying patches removes the partially extracted directory on failure.

## Test/Build Signals
Signals include wrap unit tests, dependency fallback tests, `meson subprojects`/wraptool tests, project tests with file/git/hg/svn wraps, offline `--wrap-mode=nodownload` tests, hash mismatch tests, redirect tests, and CI jobs that exercise cached package directories. Build success is visible when subprojects resolve to directories containing the required `meson.build`, `CMakeLists.txt`, or `Cargo.toml`.
