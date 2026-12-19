# lgmr-dev/.github

This repository holds the default security policy, [SECURITY.md](SECURITY.md),
and the organization profile, [profile/README.md](profile/README.md).

## Protection of main

`main` takes a change only through a pull request, with a linear history and
no bypass. It requires 0 approvals, because this repository has one maintainer
and GitHub does not let the author of a pull request approve it. When a second
person gets write access, require 1 approval.

`main` requires no status check, because this repository has no workflow.
Secret scanning and push protection are on. When a workflow runs on each pull
request to `main` and passes on one, require its checks.

This README does not prove the live settings.
`gh api repos/lgmr-dev/.github/rules/branches/main` reads the protection.
`gh api repos/lgmr-dev/.github/rulesets/<ruleset_id> --jq .bypass_actors` reads
the bypass list, with the `ruleset_id` that the first command returns.
GitHub returns the list only to an account that can edit the ruleset, and `[]`
shows no bypass.
`gh api repos/lgmr-dev/.github --jq .security_and_analysis` reads secret
scanning and push protection.
