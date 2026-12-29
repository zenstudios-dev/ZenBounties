# ZenBounties

[![Build](https://github.com/zenstudios-dev/ZenBounties/actions/workflows/build.yml/badge.svg)](https://github.com/zenstudios-dev/ZenBounties/actions/workflows/build.yml) [![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE) [![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://adoptium.net/)

An advanced, configurable player bounty system using virtual server currency for **Paper, Purpur, and Folia** Minecraft servers.

> **Status:** Phase 0 — Project Foundation (`0.1.0-SNAPSHOT`). Only the Gradle project scaffold, `ZenLib` runtime verification, and plugin lifecycle shell are implemented. Bounty gameplay features are planned.

---

## Project Overview

ZenBounties enables players and administrators to place, browse, track, and claim virtual-currency bounties on other players. The architecture emphasizes transactional consistency for economy payouts, aggregation of multiple bounties targeting the same player, interactive browsing, and anti-abuse protections against duplicate payouts and repeated kill farming.

---

## Feature Overview: Implemented vs. Planned

### Implemented (Phase 0 Foundation)

- Gradle 9.9.4 Kotlin DSL project targeting Java 21 bytecode and Paper 1.21 API (`paper-plugin.yml`).
- Required runtime dependency declaration on `ZenLib` (`load: BEFORE`, `required: true`, `join-classpath: true`) with startup API compatibility verification (`ZenBountiesPlugin`).
- JUnit 5 test harness, Spotless formatting, `-Xlint:all -Werror`, and GitHub Actions CI workflow.

### Planned Functionality (Not Yet Implemented)

- **Bounty Creation & Management:** Player-created and administrator-created bounties, configurable minimum/maximum amounts, placement taxes/restrictions, and administrative override/removal tools.
- **Aggregation & Lifecycle:** Aggregating multiple bounties targeting one player, configurable bounty expiration with refund policies, and searchable/sortable/filterable interactive bounty board GUI.
- **Payouts & Integrity:** Economy integration, configurable reward eligibility rules, atomic/transactionally consistent reward processing, and protections against duplicate payouts and kill farming (e.g., same-IP/cooldown/self-kill guards).
- **Visibility & Analytics:** Configurable bounty notifications, server-wide announcements, bounty history, and player statistics.

---

## Compatibility

### Minecraft & Server Platform Compatibility Matrix

ZenBounties targets **Minecraft 1.21 through 26.4.1** on **Paper, Purpur, and Folia** (wherever published server builds exist). Spigot and CraftBukkit are unsupported.

| Minecraft Version | Required Server Java | Paper | Purpur | Folia | Testing Status |
|---|---|---|---|---|---|
| 1.21 – 26.3 | Java 21 (1.21.x) / Java 25 (26.x) | Intended | Intended | Intended (where Folia builds exist) | Unverified on live servers |
| 26.4 | Java 25 | Experimental (alpha) | Experimental | Unavailable | Unverified on live servers |
| 26.4.1 (Primary Target) | Java 25 | Experimental (`26.4.1.build.93-beta`) | Experimental | Unavailable (latest Folia is `26.3`) | Unverified on live servers |

- `folia-supported: true` is **intentionally omitted** from `paper-plugin.yml` until bounty claim concurrency and economy interactions are implemented and verified on live Folia servers.
- Single-JAR builds emit Java 21 bytecode (`--release 21`) compiled against `paper-api:1.21-R0.1-SNAPSHOT`.

### Java Requirements

- **Runtime:** Java 21 (Minecraft 1.21.x) or Java 25 (Minecraft 26.x)
- **Build Toolchain:** JDK 21 (default) or JDK 25 (`-PbuildJava=25`)

---

## Dependencies & Optional Integrations

- **Required Runtime Dependency:** **ZenLib** (`>= 0.1.0`, installed separately in `plugins/`).
- **Planned Core Integration:** An economy provider (e.g., Vault / VaultUnlocked + compatible economy plugin via ZenLib's economy abstraction) will be required when virtual-currency bounties are implemented.
- **Planned Optional Integrations:** PlaceholderAPI (top bounties, active bounty totals, player stats), LuckPerms (permission-based limits), and WorldGuard (region claim eligibility).

---

## Installation

> No releases have been published yet. To run the Phase 0 foundation snapshot:

1. Build `ZenLib` and `ZenBounties` from source.
2. Place both `ZenLib-0.1.0-SNAPSHOT.jar` and `ZenBounties-0.1.0-SNAPSHOT.jar` in your server's `plugins/` folder.
3. Start the server; ZenBounties will verify `ZenLib` availability and log startup.

---

## Configuration

No configuration files are generated in Phase 0. Future phases will introduce validated YAML configuration for currency limits, expiration windows, anti-farming thresholds, announcement formatting, and localized MiniMessage templates.

---

## Commands and Permissions

No commands or permissions are implemented in Phase 0.

---

## Building from Source & Development Setup

ZenBounties resolves `ZenLib` automatically via a Gradle composite build when `ZenLib` is located at `../ZenLib`:

```bash
./gradlew clean check build --no-daemon
./gradlew clean check build --no-daemon -PbuildJava=25
```

Override the ZenLib path with `-PzenLibDir=/path/to/ZenLib`, or run `./gradlew publishToMavenLocal` in `ZenLib`.

Output artifact: `build/libs/ZenBounties-0.1.0-SNAPSHOT.jar`.

---

## Developer API

A public developer API (`com.zenstudios.zenbounties.api`) for querying active bounties and listening to bounty lifecycle events is **planned** for later phases. None is published in Phase 0.

---

## Development Roadmap

- **Phase 0 — Project Foundation & Documentation (Current):** Gradle Kotlin DSL scaffold, `ZenLib` dependency wiring, unit tests, CI workflow, and documentation.
- **Phase 1 — Core Domain & Transactional Persistence:** Bounty aggregate model, claim state transitions (preventing double payouts), async SQLite storage via ZenLib, and pure-Java unit tests.
- **Phase 2 — Economy, Eligibility & Anti-Farming:** Vault/economy integration via ZenLib, placement/expiration rules, kill eligibility validation, and anti-farming controls.
- **Phase 3 — Interactive Bounty Board & Customization:** Searchable/sortable/filterable GUI, localized notifications/announcements, history/statistics tracking, and admin commands.
- **Phase 4 — External Integrations & Developer API:** PlaceholderAPI expansions, protection-zone eligibility hooks, and developer events/API.
- **Phase 5 — Concurrency Stress Testing & Release:** Cross-region kill/claim race testing on Paper, Purpur, and Folia across 1.21–26.4.1 and `1.0.0` release preparation.

---

## Known Limitations

- Phase 0 contains only the plugin foundation and `ZenLib` verification; no bounty commands, persistence, or economy integrations exist yet.
- Not yet tested on live Paper, Purpur, or Folia servers.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request guidelines.

---

## License

ZenBounties is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).
