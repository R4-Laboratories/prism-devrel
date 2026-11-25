# Repository governance

Repository: [UOR-Foundation/prism-devrel](https://github.com/UOR-Foundation/prism-devrel). This is an **evidence-bounded onboarding proposal**. It does not independently establish an accountable owner, reviewer appointments, waiver authority, or GitHub protections.

## Roles and decision authority

- **Foundation organization:** The repository is under `UOR-Foundation`; organization membership does not establish a named person as repository Owner.
- **Accountable repository Owner and amendment authority:** **NOT_ESTABLISHED** pending authenticated Foundation owner confirmation.
- **Appointed Maintainers:** **NOT_ESTABLISHED**. See [MAINTAINERS.md](MAINTAINERS.md) for accepted contribution evidence.
- **Contributors:** Merged code/doc work is recorded as contribution evidence, **not** maintainership.
- **Proposed review routing:** Subject to owner acceptance, not assumed from admin permissions.

## Contribution and review process

Propose changes in a pull request. Preserve the [repository's instructions](AGENTS.md), model-source authority, generated-file boundaries, pinned SDK/template and complete `just vv` acceptance. The existing `.github/workflows/bootstrap.yml` executes `just vv` in the locked SDK for PRs, and `main`/tags also run on both native architectures. Do not bypass failures, substitute an abbreviated gate for release or treat a passing workflow as effective branch protection.

Required review count, exceptions, escalation, CODEOWNERS and final merge authority: **NOT_ESTABLISHED pending authenticated owner decision**. No permission grant or review waiver is created by this document.

## Security and amendments

Follow [SECURITY.md](SECURITY.md); do not post vulnerabilities publicly. Private intake and incident authority have not yet been established. Amend this policy only through the accepted owner/review process once established; meanwhile record the decision as open in the [Foundation tracker](https://github.com/UOR-Foundation/.github/issues/19).

## GitHub enforcement

At baseline readback (2026-11-25), `main` was reported **unprotected** with no effective rulesets and no enforced required contexts. A written rule is not a configured GitHub rule. The intended Tier 2 minimum is a PR gate, native exact-head bootstrap acceptance sourced to the verified GitHub Actions integration, and deletion/non-fast-forward protection. Do not install required contexts or bypass exceptions by guesswork. Owner-controlled settings activation must be followed by settings readback and negative/positive tests. GitHub Pages and generated-catalog automation must continue functioning with controls in place.

CI runner minutes, merge latency and monetary impact: **NOT_MEASURED**.
