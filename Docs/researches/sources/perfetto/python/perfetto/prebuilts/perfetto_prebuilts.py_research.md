# Research: sources/perfetto/python/perfetto/prebuilts/perfetto_prebuilts.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/prebuilts/perfetto_prebuilts.py`
- Implements the shared prebuilt acquisition path: select manifest entry for current platform/arch, download with `curl` into a cache, validate SHA-256, and execute or return the cached binary path.
- Key functions: `download_or_get_cached`, `get_perfetto_prebuilt(manifest, soft_fail=False, arch=None)`, and `run_perfetto_prebuilt(manifest)`. Cache location is `~/.local/share/perfetto/prebuilts`.
- Dependencies are standard library modules only (`hashlib`, `platform`, `subprocess`, etc.); platform matching uses `sys.platform.lower()` and `platform.machine().lower()`.
- Risks/study notes: checksum caching avoids recomputing file hashes but trusts the `.sha256` sidecar; download uses external `curl`; temporary filename randomness reduces, but does not fully coordinate, concurrent writers; on Unix `run_perfetto_prebuilt` replaces the current process via `os.execv`.
