# Research: sources/systemtap/nsscommon.h

Source group: `group-007653-02616e123db3`
Grouped report: `Docs/researches/groups/group-007653-02616e123db3_research.md`

## `sources/systemtap/nsscommon.h`
Purpose: mixed C/C++ header for the shared NSS support layer, exposing both pure C linkage utilities and higher-level C++ helpers.

Important symbols/configuration:
- `INIT(v,i)` macro supports defaulted parameters in C++ while remaining C-compatible.
- Internationalization macros `_`, `_N`, `_F`, `_NF`.
- C-linkage API: `nssPasswordCallback`, `nssInit`, `nssInitContext`, `nssCleanup`, `nsscommon_error`, `nssError`, `PR_Read_Complete`.
- C++ API: DB path helpers, logging, hostname extraction, optional HTTP PEM helpers, certificate DB generation/validation, `add_client_cert`, `sign_file`, `get_cert_list_from_db`, `read_cert_info_from_file`.
- `db_init_types` controls whether `add_client_cert()` initializes NSS itself, uses `NSS_InitContext`, or assumes NSS is already initialized.

Dependencies:
- Includes NSS headers (`pk11func.h`, `nss.h`), `config.h`, and optionally `libintl.h`/`locale.h`.

Integration role:
- Defines the stable interface consumed by both client/server code and any C compilation units needing NSS helpers.
- Centralizes localization and default-argument compatibility mechanics for the NSS subsystem.

Risks:
- The header exposes global-init/shutdown functions directly; incorrect call ordering by consumers can destabilize the whole NSS process state.
- Conditional APIs behind `HAVE_HTTP_SUPPORT` and C++ guards mean build configuration materially changes the available surface.

Study notes:
- Read this header as the index for the NSS subsystem: lifecycle, trust import, cert generation, file signing, and HTTP interop are the main capabilities.
