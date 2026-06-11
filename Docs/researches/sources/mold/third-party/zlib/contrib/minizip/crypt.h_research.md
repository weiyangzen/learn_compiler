# Research: sources/mold/third-party/zlib/contrib/minizip/crypt.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/crypt.h`
- Purpose: inline implementation of classic PKWARE “traditional” ZIP encryption/decryption support.
- Important symbols: `CRC32`, `decrypt_byte`, `update_keys`, `init_keys`, `zdecode`, `zencode`, and `crypthead` under `INCLUDECRYPTINGCODE_IFCRYPTALLOWED`.
- Dependencies/config: requires zlib CRC table types (`z_crc_t`) and callers to manage `pkeys`; uses `rand`, `srand`, `time` when header generation is enabled.
- Integration role: included into zip/unzip code paths to support password-protected archives using the legacy stream cipher.
- Risks: explicitly does not support AES/strong encryption; algorithm is weak by modern standards; header uses global static `calls` and `rand()` state; some arithmetic assumptions are noted as problematic on 16-bit systems.
- Study notes: this is a header-only implementation because minizip includes it conditionally into translation units that need encryption helpers.
