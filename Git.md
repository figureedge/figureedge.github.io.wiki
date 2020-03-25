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

## Create in GitHub and then pull back from Git

1. Create a repository in GitHub 
2. Initialize working directory for git to trace, ` git init`    
3. Setup remote, `git remote add origin https://github.com/figureedge/REPO-NAME.git`
4. Pull back to local server, `git pull origin master`
5. If there is already some files in GitHub, then you need `git pull --allow-unrelated-histories`
 
or

1. Have a duplicate copy from GitHub, `git clone` which will create a repository folder for you
2. Get started to work on local 
3. Whenever you're ready

```
git commit -m "first commit"
git remote add origin https://github.com/figureedge/REPO-NAME.git
git push -u origin master
```

## Git

If you get `fatal: not a git repository (or any of the parent directories): .git`, then run `git init` in working directory

Compare to Git Bash, VS Code provides more intuitive GUI 
* `git commit`
* `git push`
* `git pull`

### user account 
```
$ git commit -m "just commit"

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'T7920@DESKTOP-QKKUO5O.(none)')
```

### list file in repository 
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
* `git remote add origin https://github.com/figureedge/REPO-NAME.git`
* `git remote -v`

remove
* `git remote rm origin`







