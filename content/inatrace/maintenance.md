---
title: Maintainer handover
linkTitle: Maintainer handover
weight: 40
description: >
  State of INAtrace at 3.0.0 and how maintenance continues from January 2027.
---

*As of 13 December 2026 · Gustavo Padovan*

## Summary

INAtrace hands over at 3.0.0. All three parts ship from CI under one version number, on supported frameworks, with tests and documented contribution and release processes. In August 2026 upstream `main` did not build and the project had no tests, CI or governance documents.

From January 2027 maintenance splits into two roles (pending funding confirmation):

| Role | Person | Covers |
| --- | --- | --- |
| Maintainer (code) | Marcelo Soares Souza | Review and merge, releases, CI, dependencies, security fixes |
| Maintainer (community and governance) | Gustavo Padovan | TSC, dev sync, deployments, fork convergence, funding, AgStack |

## Repositories and ownership

All code lives under the AgStack GitHub organization, with one project board across repositories.

| Repository | Stack | License | Status |
| --- | --- | --- | --- |
| `agstack/inatrace-backend` | Java 25, Spring Boot 4.1 | MPL-2.0 | Active |
| `agstack/inatrace-frontend` | Angular 22, Node 26 | MPL-2.0 | Active |
| `agstack/inatrace-mobile` | React Native, Expo SDK 58 | MPL-2.0 | Active |
| `inatrace-platform` | Docker Compose deployment | Apache-2.0 (proposed) | Move to AgStack GitHub pending TSC decision |
| `agstack/inatrace` (meta) | Docs and project files | MPL-2.0 | Archived in favor of the AgStack docs repo |

**Admin rights:** who holds admin on GitHub, GHCR, DNS, the test and production instances, the mailing lists and Discord is still to be listed.

| Person | Admin on |
| --- | --- |
| Sumer Johal | GitHub, mailing list |
| Gustavo Padovan | Discord, LFX, mailing list |
| Brian King | LFX, mailing list |

## Dependency and security status

Every end-of-life framework flagged at the start of the 2026 interim maintainer has been replaced in 3.0.0.

| Part | August 2026 | 3.0.0 |
| --- | --- | --- |
| Backend | Spring Boot 3.3 on Java 17 | Spring Boot 4.1 on Java 25 |
| Frontend | Angular 10 (EOL 2021), Node 14 (EOL 2023) | Angular 22, Node 26 |
| Mobile | Older Expo SDK, iOS builds broken | Expo SDK 58, iOS and TestFlight restored |
| Database | MySQL only | MySQL 8.4 for existing installs; PostgreSQL recommended for new ones |

**Open security work:**

- Audit tenant isolation end to end.
- Set up a private security mailing list and update `SECURITY.md`.

## Backlog status

The [INAtrace project board](https://github.com/orgs/agstack/projects/2) is the backlog of record for all repositories. Before September 2026, issues and PRs were spread across forks, with about four open issues upstream.

Open question: confirm this list against the board at the 3.0.0 tag.

**Fork convergence:**

| Deployment | Status |
| --- | --- |
| Cameroon (Prosygma/Nitidæ) | Rebased branches reviewed; farmer import with field plot geometry upstreamed |
| Ecuador | Source code not shared; the TSC decision to share it is not yet implemented |

Classify each remaining change as upstreamable as-is, upstreamable after generalization, local-only, drift, or security-relevant. Many apparent local changes may be configuration that 3.x already supports.

## Operating the project

The processes below are documented in the repositories; this section says where to look and what not to skip.

**Releases** (`RELEASE.md`)

- One release per quarter: 3.1 in March 2027, 3.2 in June, 3.3 in September.
- Each release goes through release candidates announced on the mailing list, ships upgrade notes, and is tested for upgrade from the previous release.
- Security fixes ship as patch releases when ready, without waiting for the quarter.
- CI publishes versioned images to GHCR with provenance attestation and an SBOM.

**Security reports** (`SECURITY.md`)

- Reports arrive through private reporting in each repository.
- Notify deployment operators privately before the fix is merged or announced.
- File a GitHub Security Advisory for each fix and note it in the release.

**Deployment** ([inatrace-platform](../platform/))

- Deploys to any server reachable over SSH, with automatic HTTPS, MySQL or PostgreSQL, and scheduled backups.
- Minimum 2 CPUs and 4 GB RAM; the operator must set up an off-site backup copy and test restores.
- Instances: test.inatrace.agstack.org (testing, data may be reset) and inatrace.agstack.org (production after 3.0.0).

**CI and tests**

- Runs on every PR: HTTP-level authorization tests, fresh-install and upgrade migration tests, concurrency tests, the versioned OpenAPI contract check.
- Coverage at 3.0.0: 75.0% lines, 77.4% methods, 74.0% instructions, 58.7% branches.

## Community and governance

**Rhythms**

| What | When | Channel |
| --- | --- | --- |
| Dev sync | Weekly | Video call, notes shared |
| Maintainer report | Bi-weekly from 2027 | inatrace mailing list (lists.agstack.org) |
| TSC meeting | Monthly | Chaired by Brian King (Alliance Bioversity–CIAT) |
| AgStack cross-project TSC | Likely monthly | INAtrace lead maintainer holds the seat |
| Chat | Ongoing | Discord |

## Process lessons and recommendations

- One project board for all repositories made the backlog visible and gave the TSC one place to look.
- Release candidates announced on the mailing list brought deployments into testing before 3.0.0.
- Images cut by CI ended hand-built releases and made deployments reproducible.
- Treating fork work as an adaptation inventory, not a fork audit, kept partners engaged.
