# pui-main-deploy

Builds the public Proto-UI documentation site from the exact latest `Proto-UI/Proto-UI` `main` commit and deploys it atomically to https://pui.cyjin.dev.

- Triggered by `workflow_dispatch` from the lightweight main-change poller on the doesvm host (30 s interval); manual runs are also supported.
- `concurrency` keeps one build running and at most one pending run; each run resolves the newest `main` commit when it starts, so intermediate commits are skipped without starving builds.
- Skips building when the deployed commit already matches `main`.
- Builds with Node 24 + pnpm on a GitHub-hosted runner, then streams the gzipped static build over SSH to a restricted receiver on the origin host, which validates the tree and swaps the `current` symlink atomically.
- Deploy credentials live only in repository secrets.
