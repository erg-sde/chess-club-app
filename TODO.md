# Todo for this fork

This file is on the `claude/sharp-mendel-6i2rwn` branch only. It must never reach `main`, which stays identical to `Fishtown-Chess/chess-club-app`'s `main`, and it must never go into a pull request upstream. It belongs in an issue: move it there once Issues are turned on for the fork (Settings > General > Features), then delete this file.

## Keep `main` level with upstream from GitHub's side

Written on 2026-12-30. The fork's `main` was fast-forwarded by hand that day to upstream's `6d360aa`. Nothing keeps it level since.

GitHub has no built-in sync for a fork, so this is a small Actions workflow that calls the API behind the "Sync fork" button. Two things shape it:

- It needs a personal access token. The token Actions gives a workflow cannot push commits that change workflow files, and pushes made with it start no other workflow, so Deploy would never run after a sync.
- A scheduled workflow runs only from the default branch. A workflow file on this fork's `main` would end the fast-forward: every sync after it is a merge commit.

### Decide

- [ ] Where the workflow lives:
  - a small private repository that holds only this workflow (private, because a public repository's schedules are switched off after 60 days with no activity). The fork stays identical to upstream. Recommended.
  - or this fork's `main`. One repository instead of two, but the fork is ahead of upstream from then on, branches for upstream pull requests have to be cut from upstream's `main`, and the fast-forward check below has to go.

### Do

- [ ] Make a fine-grained personal access token limited to `erg-sde/chess-club-app`, with Contents and Workflows both read and write.
- [ ] Add it as the Actions secret `FORK_SYNC_TOKEN` in the repository that holds the workflow.
- [ ] Add the workflow below as `.github/workflows/sync-fork.yml` there, and run it once by hand.
- [ ] Delete the paused scheduled task "Sync chess-club-app fork with upstream" in Claude once the workflow has run green.

The workflow has not been run: it cannot be until the token exists.

```yaml
# Keeps the fork's main level with the repository it was forked from. Fast-forward only:
# if the fork has commits of its own, it fails instead of merging.
name: Sync fork with upstream
on:
  schedule:
    - cron: "23 10 * * *"
  workflow_dispatch:
permissions: {}
jobs:
  sync:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    env:
      GH_TOKEN: ${{ secrets.FORK_SYNC_TOKEN }}
      FORK: erg-sde/chess-club-app
      UPSTREAM: Fishtown-Chess
    steps:
      - name: Stop if the fork has commits of its own
        run: |
          ahead="$(gh api "repos/$FORK/compare/$UPSTREAM:main...main" --jq .ahead_by)"
          if [ "$ahead" != "0" ]; then
            echo "::error::The fork's main is $ahead commits ahead of upstream. Nothing was synced."
            exit 1
          fi
      - name: Sync
        run: gh api -X POST "repos/$FORK/merge-upstream" -f branch=main --jq '"\(.merge_type): \(.message)"'
```

### Know before turning it on

A sync is a push to `main`, which starts the Deploy workflow. With no secrets on the fork that run fails at its first step, as it is meant to. Once the fork has its Supabase and Cloudflare secrets, every upstream merge, migrations included, deploys to the fork's own project with nobody watching.
