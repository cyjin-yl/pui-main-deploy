# pui-main-deploy

Scheduled GitHub Actions workflow that builds the public Proto-UI documentation site from the exact latest `Proto-UI/Proto-UI` `main` commit and deploys it atomically to https://pui.cyjin.dev.

- Runs every 5 minutes; `cancel-in-progress` makes each run jump directly to the newest `main` commit.
- Skips building when the deployed commit already matches `main`.
- Pushes the gzipped static build over SSH to a restricted receiver on the origin host, which validates the tree and swaps the `current` symlink atomically.
- Deploy credentials live only in repository secrets.
