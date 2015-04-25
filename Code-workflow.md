1. Grab the task from the Trello
2. Create a feature branch: `git checkout -b khwang/feature`
3. Push the feature branch to GitHub: `git push -u origin khwang/feature`
4. Do your work on this branch, remembering to `git push` and rebasing with master often so you don't go out of sync: `git checkout master`, `git pull`, `git checkout khwang/feature`, `git rebase master`

5. Create a pull request when you're ready to merge.
6. When it's ready to go:

1. Checkout the latest master: `git checkout master` `git pull`
2. Rebase your branch on top: `git checkout khwang/feature` `git rebase master` `git push -f`
3. Merge in: `git checkout master` `git merge --no-ff khwang/feature`. No fast forward means that there will be a merge commit marking when we've merged in a feature so that we can see clearly when features get merged in.
4. Clean your branches up: `git push --delete origin khwang/feature` and `git branch -d khwang/feature`.
5. Close the pull request.