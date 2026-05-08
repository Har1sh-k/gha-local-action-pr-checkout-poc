# GitHub Actions Local Action PR Checkout PoC

Safe mirror PoC showing how a `pull_request` workflow can load a local
composite action from the checked-out PR tree.

This repository is intentionally benign. The `main` branch contains a
trusted baseline workflow and local composite action that mirror the
relevant `openai/codex` control flow. A separate fork PR can replace
`.github/actions/run-argument-comment-lint/action.yml` with a marker-only
action to demonstrate that the workflow executes the action from the PR
checkout.

Do not run this test against a production repository or someone else's
self-hosted runners.

## What This Demonstrates

The vulnerable construct is:

```yaml
- uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd
- uses: ./.github/actions/run-argument-comment-lint
```

On a fork pull request, the local action path is resolved from the
checked-out PR tree. If the PR changes that action's `action.yml`, the
modified action is what the workflow executes.

## Expected Test Flow

1. Push this trusted baseline to `main`.
2. Fork this repository from a second GitHub account.
3. In the fork, change only:

   ```text
   .github/actions/run-argument-comment-lint/action.yml
   ```

4. Open a fork PR back to this repository.
5. Approve the fork workflow if GitHub requires first-time-contributor
   approval.
6. Confirm the Actions log prints the PR-controlled marker.

The marker payload should only print a sentinel and runner context. It
should not access secrets, the network, or paths outside the workspace.

## What Is Intentionally Different From `openai/codex`

This mirror preserves the relevant trigger, changed-file gate,
checkout-before-local-action ordering, action path, action input shape,
and local composite action loading behavior.

It intentionally does not use OpenAI's self-hosted `codex-runners`
Windows pool or run the real Bazel lint command. The mirror runs on a
GitHub-hosted runner with a placeholder command so the test proves the
GitHub Actions mechanism without touching third-party infrastructure.
