# Chain-Risk CI Automation

Free, open-source GitHub Actions automation shared across **Chain-Risk** repositories.

## 1. Prow-Style `ok-to-test` Approval Bot

`.github/workflows/prow-bot.yml` gates CI execution on external pull requests without requiring an external Prow cluster or paid service:

- **External PR opened/updated:** Adds `needs-ok-to-test` (and clears any stale `ok-to-test` on `synchronize`), then posts a single idempotent approval comment.
- **Trusted authors (`OWNER`, `MEMBER`, `COLLABORATOR`, or `dependabot[bot]`):** Automatically receive `ok-to-test`.
- **Slash commands (maintainers only):**
  - `/ok-to-test` — approves CI by adding `ok-to-test` and removing `needs-ok-to-test`.
  - `/retest` — re-applies `ok-to-test` to re-trigger gated workflows.
  - `/hold` / `/unhold` — manages `do-not-merge/hold`.
  - `/lgtm` — applies `lgtm`.
- **Security:** `pull_request_target` never checks out or executes untrusted PR code.

### Adopting in a repository

Copy `.github/workflows/prow-bot.yml` into your repository (or call it), and guard your CI workflow triggers with:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, labeled]

jobs:
  tests:
    if: >-
      github.event_name != 'pull_request' ||
      github.event.pull_request.head.repo.full_name == github.repository ||
      contains(github.event.pull_request.labels.*.name, 'ok-to-test') ||
      github.event.pull_request.author_association == 'OWNER' ||
      github.event.pull_request.author_association == 'MEMBER' ||
      github.event.pull_request.author_association == 'COLLABORATOR'
```

## 2. Reusable DCO-2 & Commit Signature Check

`.github/workflows/reusable-dco.yml` complements the CNCF DCO-2 GitHub App at zero cost (cryptographic commit signing is optional):

```yaml
name: DCO
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  dco:
    uses: Chain-Risk/.github/.github/workflows/reusable-dco.yml@main
    with:
      require_verified_signature: false # optional; set true only if a repo explicitly enforces signed commits
```

Every commit is tabulated in the job's **Summary** with exact remediation instructions (`git commit -s`, `git rebase --signoff`).
