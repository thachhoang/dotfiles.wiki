```sh
git rebase -i --root --exec "git commit --amend --reset-author --no-edit"    
git filter-branch --env-filter 'GIT_AUTHOR_EMAIL=$GIT_COMMITTER_EMAIL; export GIT_AUTHOR_EMAIL'
git filter-branch --env-filter 'GIT_COMMITTER_DATE=$GIT_AUTHOR_DATE; export GIT_COMMITTER_DATE'
git log --pretty=fuller
git reset --hard ORIG_HEAD
git reflog
git log head@{61}
git reset --hard head@{61}
git amend --no-edit --date='now()'
```