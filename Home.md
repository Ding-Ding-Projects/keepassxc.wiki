# KeePassXC Material

A Windows-only fork of [KeePassXC](https://keepassxc.org) whose interface is being rebuilt in Material Design 3. The project remains unfinished. For the official supported password manager, use [keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc).

## Current verification

The October database lifecycle repair is tracked in [issue #17](https://github.com/Ding-Ding-Projects/keepassxc/issues/17) and [discussion #18](https://github.com/Ding-Ding-Projects/keepassxc/discussions/18). Focused keyless-opening and Save As regressions have passed after their corresponding failures were reproduced. Packaged native creation, complete exit, relaunch and exact readback remain unverified. The [lifecycle record](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/database-lifecycle-repair.md) separates source, test and native acceptance evidence.

The reviewed native-menu source is integrated on main at [`6bf281f2d3094dac25abd66801d4434e47c011de`](https://github.com/Ding-Ding-Projects/keepassxc/commit/6bf281f2d3094dac25abd66801d4434e47c011de). Its focused offscreen suite recorded **31 passes, zero failures and no timeout**, with separate red-before-green evidence. Menus now receive local search and an inline regular-expression builder while preserving action ownership and callbacks. Invalid or resource-limited Select searches clear stale selectable results. Native rendering, keyboard grabs and the full display/accessibility matrix remain unverified; non-QMenu adapters and the remaining universal features are unfinished.

The documentation workflow at that integration failed because the newly documented article was absent from the immutable content manifest. A separate combined integration candidate is repairing the manifest and category recognition, with the complete website bundle and relevant Qt suites required before delivery. The last locally validated published main package is [v2.8.29801](https://github.com/Ding-Ding-Projects/keepassxc/releases/tag/v2.8.29801), which predates these menu changes.

Native compilation, focused update/title-bar/tab/GUI checks, and local unsigned Squirrel package-byte verification have passed at the exact candidates in the [repair verification record](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/repair-verification-2026-09.md). The updated [website](https://ding-ding-projects.github.io/keepassxc/) is published and displays release-derived download metadata.

Actual drag gestures, an older installed version updating to the new version, and the full per-surface feature inventory remain incomplete. The older inventory's **1 of 172 summary rows** is historical source-level accounting, not complete native acceptance. A more precise per-destination capability and evidence inventory is under independent review. A published installer is not a substitute for those acceptance checks.

| Page | Contents |
| --- | --- |
| [Building](./Building.md) | Supported native build and unsigned packaging route |
| [Material Design](./Material-Design.md) | Earlier interface design documentation, subject to current inventory limitations |
| [Passkeys](./Passkeys.md) | Earlier passkey registration and saving documentation |
| [Current verification](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/repair-verification-2026-09.md) | Exact checks, package hashes and remaining acceptance |
| [Native menu search](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/search/context-menu-search.md) | Local menu filtering, inline regex builder, evaluation bounds and remaining native acceptance |

The current lifecycle and complete-interface discussion is [#18](https://github.com/Ding-Ding-Projects/keepassxc/discussions/18), with complete feature delivery in [#12](https://github.com/Ding-Ding-Projects/keepassxc/issues/12). Earlier repair evidence remains in [#16](https://github.com/Ding-Ding-Projects/keepassxc/discussions/16) and compilation history in [#15](https://github.com/Ding-Ding-Projects/keepassxc/issues/15).
