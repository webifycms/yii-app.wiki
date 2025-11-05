1. Sync the branches first, get the latest code from `main` and update the `local` branch.

```bash
git checkout main
git pull
git checkout local
git rebase main
```

2. Work on the local branch. Do all the development and testing on the local branch.
   And when the feature is done or the bug is fixed, commit the changes.

```bash
git add .
// For a single-line commit message
git command -m "The commit message"
// For multi-line commit message
git commit -m "
> * Commit message 1
> * Commit message 2"
```

3. Create a new feature branch from main (make sure the main branch is up to date).

```bash
git checkout main
git pull
// The branch name should: `issue-{number}-description`
git checkout -b issue-20-fix-configurations
```

4. Time to cherry-pick the commit, the magic step. "cherry-pick" the commit to the new feature branch.

```bash
// Get back to the local branch to get the commit hash
git checkout local
git log
// From the log copy, the commit hash (hdfQFgfu1255) is needed to cherry-pick
git checkout issue-20-fix-configurations
git cherry-pick hdfQFgfu1255
```

5. Finally, push and create a pull request.

> ⚠️ Don't ever push the local branch to the remote.