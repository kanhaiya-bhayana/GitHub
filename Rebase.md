# 1. Switch to your feature branch
git checkout feature-branch

# 2. Fetch latest changes
git fetch origin

# 3. Rebase onto release branch
git rebase origin/release-branch -i


### If conflicts appear
# Open conflicted files, fix them
git add <resolved-files>

# Continue rebase
git rebase --continue


### After rebase completes
# Force push (safe because it's your feature branch)
git push --force
