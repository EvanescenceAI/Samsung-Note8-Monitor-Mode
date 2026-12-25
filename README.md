# Samsung Galaxy Note 8 Monitor Mode

> **Experimental / Under Development — source preview only.**
> This is a research prototype, not an installable or flashable release. Do not flash the files from this repository. Neither monitor-mode operation nor frame transmission has been verified on hardware.

## Download the expanded experimental source

The [v0.1.0-alpha source prerelease](https://github.com/EvanescenceAI/Samsung-Note8-Monitor-Mode/releases/tag/v0.1.0-alpha) includes a 115 MiB kernel-source snapshot, patches, and documentation. Vendor binary dependencies are omitted. This is a source archive, not a flashable package.

## Target

- Samsung Galaxy Note 8 Exynos (SM-N950F / greatlte), Android 9 (Pie)
- Broadcom BCM4361 B2 internal Wi-Fi
- Samsung Linux kernel source version 4.4.111
- Compared against a stock 4.4.111-21737876 configuration: all 4,505 configuration options matched. This does not establish identical source revision, boot compatibility, or firmware behavior.

## What is included

- `patches/rx-monitor-experimental.patch`: receive-only prototype for the existing driver monitor path, using standard interface handling and retaining firmware capability and authorization checks. It does not implement frame injection.
- `patches/host-fips-gcc14-compat.patch`: missing host-build utility declarations for newer GCC. No cryptographic or security logic was changed.
- `BUILD-STATUS.md`: reproducible baseline and compilation verification summary.
- `COPYING`: upstream kernel license.

## Validation status

| Check | Result |
| --- | --- |
| Original driver compilation | Passed |
| Experimental driver compilation | Passed |
| Original full kernel Image build | Passed (exit code 0, ARM64) |
| Original Image configuration comparison | 4,505 / 4,505 entries matched |
| Experimental full kernel and boot packaging | Not validated |
| Actual monitor reception on hardware | Not validated |
| Monitor transmission / injection | Not implemented |
| Other device or ROM compatibility | Not established |

This project is for development and source review in an authorized lab. The original phone system was not modified, and no flashable ZIP, personal boot image, or device data is included. Back up and independently verify device-specific compatibility before considering any future installation.

## Sources and license

The base kernel is available through the [Samsung Open Source Release Center](https://opensource.samsung.com/) for SM-N950F. The applicable upstream kernel license and copyright notices remain in force. The source changes are distributed under the same GPL-2.0-only terms; see `COPYING`.
