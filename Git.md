## Create in Git and then push to GitHub

1. Existing folder open by batch
2. Create `README.md` `LICENSE.md` `.gitignore`
3. Push to GitHub

```
echo "# test" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/figureedge/REPO-NAME.git
git push -u origin master
```

## Create in GitHub and then pull back to Git

1. Create in GitHub 
2. Pull back to local server 
 
## Git

Compare to Git Bash, VS Code provides more intuitive GUI 
* `git commit`
* `git push`
* `git pull`


### List file in repository 
* `git ls-files` 
* `git ls-tree --full-tree -r --name-only HEAD`

### each time update ignore file 
```
git rm -r --cached .
git add .
git commit -m ".gitignore is now working"
```

### remote 
https://help.github.com/en/github/using-git/managing-remote-repositories

https://www.educative.io/edpresso/how-to-delete-remote-branches-in-git

add
* `git remote`
* `git remote add name`
* `git remote -v`

remove
* `git remote rm name`







