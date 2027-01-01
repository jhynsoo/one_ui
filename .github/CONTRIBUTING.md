# Contributing to one_ui

We use GitHub Flow. Start each change from the latest `master` and open a
pull request back to `master` from a short-lived branch.

1. Run the [development checks](../README.md#development-checks).
2. Keep the branch up to date with `master`, resolve review conversations,
   and wait for `CI Gate` to pass before merging.
3. After merging, check the `master` CI run and the widget catalog deployment.
   Delete the merged branch when it is no longer needed.

Merging deploys the catalog to GitHub Pages, not the package to pub.dev.
For a release, run **Release validation** on the intended `master` commit
before publishing or tagging. Publish from that same commit, then tag it
and create the GitHub release.
