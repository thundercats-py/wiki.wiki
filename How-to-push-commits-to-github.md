If you got your ssh keys configured before cloning the repository and you cloned with ssh rather than https you should be all set to push changes to github. Git automatically configures the clone source as the origin remote for your local repository. If you cloned with https you might want to change the remote url to ssh. You can see the configured remotes for the current repository by typing `git remote` and you can get detailed information about the status of the remote by typing git remote show <remote_name>.

```bash
$ git remote
origin
$ git remote show origin
* remote origin
  Fetch URL: https://github.com/thundercats-py/alien_invasion.git
  Push  URL: https://github.com/thundercats-py/alien_invasion.git
  HEAD branch: master
  Remote branches:
    master                            tracked
    refs/remotes/origin/new_branch    stale (use 'git remote prune' to remove)
    refs/remotes/origin/readme_update stale (use 'git remote prune' to remove)
    tests                             tracked
  Local branches configured for 'git pull':
    master merges with remote master
    tests  merges with remote tests
  Local refs configured for 'git push':
    master pushes to master (up to date)
    tests  pushes to tests  (up to date)
```

Now that we know the remote is currently configured to https, we can change it to ssh like this:

```bash
$ git remote set-url origin git@github.com:thundercats-py/alien_invasion.git
```

Running `git remote show origin` again should show that the url is now `git@github.com:thundercats-py/alien_invasion.git`

If you downloaded the zip archive instead of cloning you can set the remote with this command:

```bash
$ git remote add origin git@github.com:thundercats-py/alien_invasion.git
```

Now we're ready to push our new branch up to github.

```bash
$ git checkout -b <branch> # Make sure your new branch is checked out
$ git push -u origin <branch>
```

The push command sends code to a remote repository. The -u flag sets the remote name that follows it as the upstream to push the branch to. The last argument is the name for the branch on the remote server so you can give the remote branch a different name from your local branch if you choose.

Our project is currently configured to protect the master branch so all pushes should be done with a feature branch. Since feature branches only need to stick around for as long as it takes to code a feature they tend to stick around only as long as they're needed so you may need to refer back to this section until it sticks.