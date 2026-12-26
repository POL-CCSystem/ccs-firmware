# CCS firmware

Ready-to-install firmware for the Camper Control System: the central display and all modules.
This repository holds binaries only. Source code is kept elsewhere.

> Status: in preparation. There are no releases yet, and over-the-air update is not available on devices so far.

## How updates work

Open **Settings → General → Check for update** on the display. The display reads the list of
versions from the latest release and offers the updates that fit your devices. Nothing has to be
downloaded by hand.

## What a release contains

| File | Purpose |
| --- | --- |
| `manifest.json` | Current version, size, SHA-256, signature and address of every firmware |
| `<Module>_hw<N>_<version>.bin` | Firmware for one device type and board revision |

- The release tag is its date and number, for example `2026.12.26-1`.
- A release holds only the files that changed. `manifest.json` always lists all devices and may
  point to files in earlier releases.
- Releases marked **Pre-release** are for testing. Displays do not see them.
- Published files are never replaced. A fix is always a new version.

Every firmware is signed. A device refuses a file that is unsigned, damaged, or made for another
device type or board revision.
