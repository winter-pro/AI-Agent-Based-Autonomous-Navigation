# Contributing

The default branch (`main`) should contain only reviewed updates. Use a feature or documentation branch for all proposed changes.

1. Sync your local branch with `main`.
2. Create a branch, e.g. `docs/integration-update` or `feature/depth-scan`.
3. Commit the changes and push that branch to GitHub.
4. Open a pull request targeting `main`. Explain what changed, what was tested, what remains unverified and any safety implications.
5. Request review from one or more team members who have write access. At least **one other authorized collaborator** must approve the pull request before merging. Authors must not approve their own work.
6. Address review feedback; if the change is revised, request a fresh review.
7. Merge only after approval and all required checks have passed.

## Repository policy

A repository administrator should protect `main` using a GitHub branch protection rule or branch ruleset: require a pull request, at least one approving review, dismiss stale approvals, prevent direct/force pushes and avoid administrator bypass where possible. Confirm the rule is actually active in GitHub Settings; documentation alone does **not** enforce it.

Keep evidence honest and protect private data: no passwords, Wi-Fi credentials, secrets, private network identifiers or personal details in public commits/screenshots. Keep third-party source and licenses separate. For hardware changes, report bench tests and avoid autonomous motion before safety gates are met.
