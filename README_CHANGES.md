# Changes in vscp-doc-firmware

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: link to the documentation at the top of the README
- Updated to the current vscp-firmware (8bc7c26): the Level II pages describe the firmware context (`vscp_frmw2_firmware_context_t`) and the callback table (`vscp_frmw2_ops_t`) that replaced `vscp_frmw2_config` and the `vscp_frmw2_callback_xxx()` functions, which callbacks are mandatory and what the firmware does when an optional callback is NULL (vscp-firmware 3c5e5a5), FetchContent, `crcInit()`, event ownership, `vscp_frmw2_setup_event()`, the current `vscp_event_t`, the Level II register map and the link protocol commands
- Level I callbacks: `vscp_getRegisterPagesUsed`, `vscp_goBootloaderMode(algorithm)` and the new `vscp_getFirmwareCode`; family code and type are read from the standard registers
- Links and paths point to the `src` folder of vscp-firmware (it was `common`), and vscp-class.h/vscp-type.h to vscp-firmware
- The sidebar lists the Level I decision matrix, the Level II callbacks and firmware helper pages, and the module reference of vscp-firmware

## v1.6.5 - 2025-09-25

- Fixed links that broke after URL changes (d57d3ac)
- Added implemention details (90e81d9)
- Added docs about level II callbacks (bdfc5cb)
