# Agent instructions

WordPress AH JWT Auth Plugin.

## Org rules

The org engineering rules are the statements in [`blavity/governance`](https://github.com/blavity/governance/tree/main/statements) under `statements/`. Before a change to code, infrastructure, CI, auth, data handling, docs or dependencies, use the `statements` skill to load the domains the change touches. Outside a `blavity/governance` checkout, read the skill and the statement files with `gh`:

```bash
gh api repos/blavity/governance/contents/.claude/skills/statements/SKILL.md -H "Accept: application/vnd.github.raw"
gh api repos/blavity/governance/contents/statements/invariants.yaml -H "Accept: application/vnd.github.raw"
```

If a read fails, say so. Do not act on a rule from memory.

- An `enforced` statement blocks a merge. An `approved` statement is advice. If you depart from one, say why in the pull request.
- Cite a statement id, for example `api.openapi-contract`. ADRs are retired and are history only. Do not cite an ADR as a rule.
- Org rules change only through a pull request to `statements/` in `blavity/governance`. An org rule wins over a repo-local rule (`conventions-and-docs.org-rules-win`).

## Agents

An agent opens pull requests. One human merge is the approval. The session that wrote a change does not merge it. An agent never merges to a protected branch. A proposer is a registered machine identity or an owner-identity session (`invariant.merge-is-the-approval`, `agents.registered-proposer`).

## Invariants

These are copied from `statements/invariants.yaml`, and that file wins on any difference. Every invariant is `enforced`. If a change would break one, stop and say so. A departure is allowed only under an unexpired entry in `statements/exceptions.yaml` that names the invariant and covers the exact scope. Cite the entry id in the pull request.

<!-- invariants:product:begin -->

- **I9** `invariant.managed-provider-authenticates-customers`. Only the managed identity provider authenticates a customer. No product service mints a customer token or accepts a subject asserted in a request body. A record keys on issuer and subject, never on email.
- **I10** `invariant.shared-token-verification`. A service verifies a token only through the shared auth library, with issuer, client and algorithms pinned from configuration. A hop that carries a person carries that person's credential and the caller's machine credential.
- **I11** `invariant.no-staff-rights-in-customer-tokens`. A customer token never carries staff rights. Staff sign in with Google Workspace behind Cloudflare Access, and membership of a Workspace group with a named owner is the grant. No grant store, no Cedar, no scope tree, no provisioner. The one exception is a contractor on a short job, who signs in with a one-time PIN under an Access policy that names the email, a fixed limited role and an end date in code.
- **P1** `invariant.erasure-reaches-every-store`. Every store, cache or log of personal data is in the data map with an erasure disposition, and the erasure run reaches it. No processor receives personal data without a delete route.
- **P2** `invariant.compliance-never-flagged`. Erasure, detection and other compliance behavior is never behind a feature flag.
- **P3** `invariant.per-user-key-encryption`. Class-2 fields are encrypted under a per-user key. Erasure deletes that key. The key store sits outside the data backup set.
- **P4** `invariant.no-secrets-in-logs`. A log never contains a credential or a sensitive payload.
- **P5** `invariant.model-calls-through-gateway`. A model call goes only through the AI gateway, and provider keys live only in the gateway.
- **P6** `invariant.product-post-quantum-cryptography`. Product services meet the post-quantum floor of I12 for every public-key exchange and token signature they own. Token verification uses only algorithms pinned in the shared auth library configuration, as I10 requires.

<!-- invariants:product:end -->

## Repository conventions

- Package manager: Composer. Run the scripts declared in `composer.json`.
