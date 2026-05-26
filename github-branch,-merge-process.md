## Note on branches

You will see 5 branches in ESCOMP/mizuRoute repository: 

### main branch
MPI parallel version. Pull request from other branches for merging and tagged as version from this branch. 

`cesm-coupling` branch was copied to this in July 2 2025, for further development.

### serial branch (inactive)
Pprevious `main` branch was renamed to this on July 2nd 2025, and locked since then. 

### cesm-coupling branch (inactive)
This branch was copied to main on July 2nd 2025, and cesm-coupling has been locked (no more changes allowed).

see [how to rename a branch in git](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/renaming-a-branch)

Please see [discussion #540](https://github.com/ESCOMP/mizuRoute/discussions/540)

## Note on pull-request

Merging branches in ESCOMP require pull-request.  No direct merge by git push is allowed (it is blocked)

**Current practice:**

Just pull-request a working branch in personal git repository to main branch.

**Previous practice:**

Used `develop` branch. Pull-request a working branch in personal git repository to develop branch, and when `develop` branch is ready to be tagged, execute pull request ESCOMP/develop to ESCOMP/main at remote git repository, add adequate notes (see example of previous pull-request). The title of pull-request is version name. Then perform merge (no squash, no rebase, so include merge commit). 

As more developer wants to PR to main branch, we consider restoring `develop` branch and this practice again. 