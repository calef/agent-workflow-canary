# agent-workflow-canary

A throwaway public repository that exists to run the stranger test for
[nifeos/agent_workflow#131](https://github.com/nifeos/agent_workflow/issues/131): it adopts the
`repo-owner` role from `nifeos/agent_workflow` from outside the nifeos and partsfoundry
organizations, using only what `agent_workflow` publishes.

The adopter's own configuration lives here at `adopter/repo-owner.toml` and is passed to the
scripts through `REPO_OWNER_CONFIG`. The issues in this repository are the test's residue and are
kept for a reader of the test; the repository is meant to be archived once the test is done.

Nothing here is a nife helper: this organization has no claim command, so the configuration sets
`[claim] command = ""`.

## Runs

- Issue #9: done.
