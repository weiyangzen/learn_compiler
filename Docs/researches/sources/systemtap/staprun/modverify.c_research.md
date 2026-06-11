# Research: sources/systemtap/staprun/modverify.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/modverify.c`
Purpose: verify signed kernel modules against certificates in the SystemTap NSS database.

Important symbols/configuration:
- `verify_module()` loads signature bytes, initializes NSS/NSPR, iterates all certs in `SYSCONFDIR "/systemtap/staprun"`, extracts public keys, and tests verification.
- `verify_it()` prefers SHA-256, then falls back to SHA-1 for backward compatibility.
- `nsscommon_error()` is the error callback expected by shared NSS helper code.

Dependencies:
- NSS/NSPR headers and libs.
- Shared helper layer `../nsscommon.h` / `../nsscommon.cxx`.
- Result codes from `modverify.h`.

Integration role:
- Optional security path compiled only with `HAVE_NSS`; used to decide whether a module is trusted, altered, or unverifiable before load.

Risks:
- Signature file is fully read into memory.
- SHA-1 fallback preserves compatibility but weakens modern crypto posture.
- Several error paths return after `PR_Cleanup()`/`nssCleanup()`, but ownership flow is manual and easy to regress.

Study notes:
- Verification is cert-agnostic: it tries every cert in the DB until one succeeds or a decisive failure occurs.
- `MODULE_UNTRUSTED` is not treated the same as I/O/NSS failure; that distinction matters to callers.
