Useful commands:
```sh
git rebase -i --root --exec "git commit --amend --reset-author --no-edit"    
git filter-branch --env-filter 'GIT_AUTHOR_EMAIL=$GIT_COMMITTER_EMAIL; export GIT_AUTHOR_EMAIL'
git filter-branch --env-filter 'GIT_COMMITTER_DATE=$GIT_AUTHOR_DATE; export GIT_COMMITTER_DATE'
git filter-branch --commit-filter 'export GIT_AUTHOR_EMAIL=$GIT_AUTHOR_EMAIL; git commit-tree "$@"'
git log --pretty=fuller
git reset --hard ORIG_HEAD
git reflog
git log head@{61}
git reset --hard head@{61}
git amend --no-edit --date='now()'
```
Move all files of a repository into a sub-folder.
```sh
git filter-branch --prune-empty --tree-filter '
  # dir exists?
  if [[ ! -e "sub-dir" ]]; then
    mkdir -p "sub-dir"
    git ls-tree --name-only $GIT_COMMIT | xargs -I files mv files "sub-dir"
  fi'
```
Same command on one line:
```sh
git filter-branch --prune-empty --tree-filter 'if [[ ! -e "sub-dir" ]]; then mkdir -p "sub-dir"; git ls-tree --name-only $GIT_COMMIT | xargs -I files mv files "sub-dir"; fi'
```
Pull from another local repo:
```sh
git remote add proj-1 ../proj-1
git pull proj-1
```