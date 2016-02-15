## Remove last commit (not pushed)

```sh
git reset --hard HEAD~1
```

Sources:

* [Git Delete Last Commit](http://nakkaya.com/2009/09/24/git-delete-last-commit/)
* [How do you undo the last commit?](http://stackoverflow.com/questions/52704/how-do-you-discard-unstaged-changes-in-git)

## Git pull = git fetch + git merge FETCH_HEAD

Git pull = 

```sh
git fetch
git merge FETCH_HEAD
```

Source: [Git pull from Git-scm.com](http://git-scm.com/docs/git-pull)