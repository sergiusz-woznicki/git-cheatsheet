# git-cheatsheet

```
# info
git status              # working tree status, staged/unstaged changes, merge/rebase state
git branch -vv          # local branches, tracking branches, ahead/behind information

# sync remote refs (safe)
git fetch origin -p -P  # download remote updates, prune deleted remote-tracking branches

# update current branch
git pull --ff-only      # fetch + fast-forward only; fail if a merge commit would be required

# restore / discard changes
git reset --hard HEAD         # discard all local changes, return to current commit
git reset --hard origin/main  # make branch and files exactly match origin/main

# untracked files
git clean -fdn         # dry run, show what would be deleted
git clean -fd          # delete untracked files and directories

# review a branch without creating a merge commit
git merge --no-commit --no-ff <branch>  # apply merge changes, stop before commit
git merge --abort                       # cancel the pending merge

# diff / review
git diff                       # unstaged changes
git diff --staged              # staged changes
git diff main..feature         # what feature introduces compared to main

# review single commit changes in Mendix Studio Pro
git switch -C temp-rev <commit>^	# <commit>^ = parent of this commit = state directly before it
git cherry-pick -n <commit>			# apply commit changes without creating a new commit

# branches
git branch -a                  # all local and remote branches
git branch -r                  # remote branches only
git switch <branch>            # switch branch
git switch -c <branch>         # create and switch to a new branch

# history: alias
git config --global alias.hist "log --graph --exclude=refs/notes/* --all --date=short --pretty=format:'%C(yellow)%h%C(reset) %ad %C(cyan)%an%C(reset)%C(auto)%d%C(reset) %s'"
git hist

# history: raw log
git log --oneline --graph --decorate --all   	# compact history view
git reflog                                   	# HEAD history, useful after resets
# 3 last commits, format: 1 line per commit, filtered by branch
git log -3 --oneline             <branch> 	 	# commits only, no touched files
git log -3 --oneline --name-only <branch>    	# with list of touched files
git log -3 --oneline --name-status <branch>		# with list of touched files, with status (short format: M, D, A, Rnnn)

# stash
git stash                # temporarily save local changes
git stash pop            # restore and remove latest stash
git stash list           # list stashes

# Mendix-style branch review
git reset --hard origin/main
git merge --no-commit --no-ff origin/feature/XYZ

# => changes appear in Studio Pro "Changes"
# accept merge:
git commit

# discard merge:
git merge --abort

# resolve merge conflicts per <files>, using theirs (or --ours)
git checkout --theirs -- <files>
git add <files>

#############################################
# single-branch vs multi-branch (full) clone
git clone <repo-url>                        # default = multi-branch clone
git clone --single-branch <repo-url>        # single-branch clone (one branch only)
git clone --depth 1 <repo-url>              # shallow clone (also single-branch by default!)

# check
git config --get-all remote.origin.fetch    # +refs/heads/main:refs/remotes/origin/main = single-branch
                                            # +refs/heads/*:refs/remotes/origin/*       = multi-branch
git rev-parse --is-shallow-repository       # true = shallow clone (truncated history)

# back to multi-branch (the fix)
git remote set-branches origin '*'          # REPLACES the existing refspec
git fetch origin                            # download branch list and their commits
git branch -r                               # verify remote branches are visible

# shallow -> full history (only if the check above says true)
git fetch --unshallow

# WARNING (PowerShell/bash): the argument must be '*', nothing else.
# Don't paste "# comments" into the command - they get treated as a branch name
# and corrupt the config (then even set-branches '*' fails with "invalid refspec").

# repair a corrupted refspec (when set-branches no longer works)
git config --replace-all remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
git config --get-all remote.origin.fetch    # verify
#############################################
```
