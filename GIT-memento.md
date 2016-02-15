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

## Create tag (local + remote)

```sh
git tag -a $MYTAG -m "$MYTAG"
git push origin $MYTAG
```


## Remove tag (local + remote)

```sh
git tag --delete $MYTAG
git push --delete origin $MYTAG
```

Source: [How to delete a remote tag?](http://stackoverflow.com/questions/5480258/how-to-delete-a-remote-tag)
