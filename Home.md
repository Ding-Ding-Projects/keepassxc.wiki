# KeePassXC Material

A Windows-only fork of [KeePassXC](https://keepassxc.org) whose interface is being rebuilt in Material Design 3. The project remains unfinished. For the official supported password manager, use [keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc).

## Current verification

The October database lifecycle repair is tracked in [issue #17](https://github.com/Ding-Ding-Projects/keepassxc/issues/17) and [discussion #18](https://github.com/Ding-Ding-Projects/keepassxc/discussions/18). Focused keyless-opening and Save As regressions have passed after their corresponding failures were reproduced. Packaged native creation, complete exit, relaunch and exact readback remain unverified. The [lifecycle record](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/database-lifecycle-repair.md) separates source, test and native acceptance evidence.

Native compilation, focused update/title-bar/tab/GUI checks, and local unsigned Squirrel package-byte verification have passed at the exact candidates in the [repair verification record](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/repair-verification-2026-09.md). The updated [website](https://ding-ding-projects.github.io/keepassxc/) is published and displays release-derived download metadata.

Actual drag gestures, an older installed version updating to the new version, and the full per-surface feature inventory remain incomplete. The latest inventory reports **1 of 172 rows green**. A published installer is not a substitute for those acceptance checks.

| Page | Contents |
| --- | --- |
| [Building](./Building.md) | Supported native build and unsigned packaging route |
| [Material Design](./Material-Design.md) | Earlier interface design documentation, subject to current inventory limitations |
| [Passkeys](./Passkeys.md) | Earlier passkey registration and saving documentation |
| [Current verification](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/repair-verification-2026-09.md) | Exact checks, package hashes and remaining acceptance |

The current repair discussion is [#16](https://github.com/Ding-Ding-Projects/keepassxc/discussions/16), with compilation tracked in [#15](https://github.com/Ding-Ding-Projects/keepassxc/issues/15) and complete feature delivery in [#12](https://github.com/Ding-Ding-Projects/keepassxc/issues/12).
