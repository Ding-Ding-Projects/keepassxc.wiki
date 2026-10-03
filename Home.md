# KeePassXC Material

A Windows-only fork of [KeePassXC](https://keepassxc.org) whose interface is being rebuilt in Material Design 3. The project remains unfinished. For the official supported password manager, use [keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc).

## Current verification

The October database lifecycle repair is tracked in [issue #17](https://github.com/Ding-Ding-Projects/keepassxc/issues/17) and [discussion #18](https://github.com/Ding-Ding-Projects/keepassxc/discussions/18). Focused keyless-opening and Save As regressions have passed after their corresponding failures were reproduced. Packaged native creation, complete exit, relaunch and exact readback remain unverified. The [lifecycle record](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/database-lifecycle-repair.md) separates source, test and native acceptance evidence.

The reviewed menu, shared-motion, vault-sizing and evidence-inventory units are integrated on main at [`8f366c10997a4d0a88ce295ba79e4d22e8cde882`](https://github.com/Ding-Ding-Projects/keepassxc/commit/8f366c10997a4d0a88ce295ba79e4d22e8cde882). The combined offscreen Qt suites recorded **90 passing entries, zero failures, zero skips and no timeout**, with separate red-before-green evidence. Menus receive local search and an inline regular-expression builder while preserving action ownership and callbacks. Shared motion honors reduced-motion preferences, and hidden vault panes restore remembered sizes when first shown. Native rendering, keyboard grabs and the full display/accessibility matrix remain unverified; non-QMenu adapters and remaining universal features are unfinished.

The omitted-article documentation failure was repaired. The current immutable manifest contains **39 articles**; **94 inventory checks and 3 category checks passed**, and the complete website bundle passed against the delivered source. The [documentation workflow](https://github.com/Ding-Ding-Projects/keepassxc/actions/runs/37157815600) is green. The [current main package build](https://github.com/Ding-Ding-Projects/keepassxc/actions/runs/37157815598) remains in progress at this record's observation. The last locally downloaded and validated main package remains [v2.8.29801](https://github.com/Ding-Ding-Projects/keepassxc/releases/tag/v2.8.29801), which predates these interface changes.

Native compilation, focused update/title-bar/tab/GUI checks, and local unsigned Squirrel package-byte verification have passed at the exact candidates in the [repair verification record](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/repair-verification-2026-09.md). The updated [website](https://ding-ding-projects.github.io/keepassxc/) is published and displays release-derived download metadata.

Actual drag gestures, an older installed version updating to the new version, and full per-surface feature acceptance remain incomplete. The older inventory's **1 of 172 summary rows** is historical source-level accounting. The current inventory explicitly defines **106 surfaces, 89 feature groups and 998 capabilities**, yielding **9,434 surface/feature groups and 105,788 evidence cells**. The product checker remains incomplete with **0 current cells verified**. These counts describe evidence obligations, not distinct defects or proof that implementation is absent everywhere.

The [finite native smoke and capture sequence](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/interface-completion.md) requires isolated startup, ten synthetic entries across two groups, atomic save, actual Quit and proven exit, a distinct relaunch, exact local field comparison, and positional reopening through spaces and Cantonese characters. It also covers the changed menus, motion, vault sizing and startup exclusions. Genuine per-click screenshots must bind to the source and executable and pass privacy review before publication in chat, the repository, README and website. The approved native route remains unavailable. Historical September images lack executable provenance and cannot satisfy current packaged acceptance.

| Page | Contents |
| --- | --- |
| [Building](./Building.md) | Supported native build and unsigned packaging route |
| [Material Design](./Material-Design.md) | Earlier interface design documentation, subject to current inventory limitations |
| [Passkeys](./Passkeys.md) | Earlier passkey registration and saving documentation |
| [Current verification](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/repair-verification-2026-09.md) | Exact checks, package hashes and remaining acceptance |
| [Native menu search](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/search/context-menu-search.md) | Local menu filtering, inline regex builder, evaluation bounds and remaining native acceptance |
| [Complete interface acceptance](https://github.com/Ding-Ding-Projects/keepassxc/blob/main/docs/features/delivery/interface-completion.md) | Explicit capability inventory, evidence requirements and finite packaged smoke sequence |

The current lifecycle and complete-interface discussion is [#18](https://github.com/Ding-Ding-Projects/keepassxc/discussions/18), with complete feature delivery in [#12](https://github.com/Ding-Ding-Projects/keepassxc/issues/12). Earlier repair evidence remains in [#16](https://github.com/Ding-Ding-Projects/keepassxc/discussions/16) and compilation history in [#15](https://github.com/Ding-Ding-Projects/keepassxc/issues/15).
