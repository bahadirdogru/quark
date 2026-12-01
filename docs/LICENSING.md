# Licensing

This fork of quark is free software under the **GNU Affero General Public
License, version 3 only** (`AGPL-3.0-only`). There is one edition. The full
text is in [`LICENSE`](../LICENSE).

Copyright (C) 2026 Lucas Olopes. Third-party components remain under the
license of their respective owners.

## What was removed from upstream

[Upstream quark](https://github.com/lucasolopes/quark) is open core: it keeps
some directories under the quark Enterprise Edition License. This fork removed
that part, so nothing here is covered by that license.

| Removed | Paths |
|---|---|
| Enterprise server code (workspaces, invites, domains, SSO domains, per-tenant identity, Keycloak provisioning, plans, Stripe billing) | `src/ee/` |
| Enterprise panel screens | `web/src/ee/`, `web/src/lib/ee-stub.tsx`, `web/vitest.ee.config.ts` |
| License and entitlement seams | `src/api/license.rs`, `src/api/entitlement.rs` |
| Build flags | the `ee` cargo feature, `VITE_QUARK_EE` |
| Tests of the removed features | `tests/billing_it.rs`, `tests/domains_it.rs`, `tests/invites_it.rs`, `tests/oidc_config_it.rs`, `tests/plan_community_it.rs`, `tests/plan_it.rs`, `tests/sso_domains_it.rs`, `tests/workspace_it.rs` |
| Upstream workflows | `.github/workflows/cla.yml`, `deploy.yml`, `release.yml` |

Some documents inherited from upstream still mention these features. They are
kept for reference and do not describe anything this fork ships.

## What the AGPL asks of you

Section 13 says that if you run a modified quark as a network service, the
people using it are entitled to your modifications under the same license.

Upstream offers commercial licenses of its core. This fork cannot grant them.

## Contributing

Contributions to this fork are accepted under the AGPL-3.0-only. You keep
ownership of your contribution.
