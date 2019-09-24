## Option A:
Work on your branch (maybe create a new branch to lessen possible confusion) and as soon as the PR is merged rebase your work onto the updated master branch.

## Option B:
If you are confident that the PR (I assume against master) will be accepted as-is you could do something like the following:
```bash
$ git checkout master
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'
$ git checkout -b future-master
Switched to new branch 'future-master'
$ git merge working
```
This should result in future-master having the same state as master will be in after the PR.

Continue working (maybe create a new branch for less confusion) and as soon as the PR gets merged you rebase your work:
```bash
$ git fetch origin
$ git rebase origin/master
```
The amount of merge conflicts should be minimal (in most cases zero)

https://stackoverflow.com/questions/46120189/sane-way-to-continue-working-on-local-git-repo-while-awaiting-a-pull-request