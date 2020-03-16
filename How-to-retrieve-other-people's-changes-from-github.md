You have two choices here, you can use `git fetch` to retrieve all changes in any configured remote branches and then use `git merge` to merge a remote branch into a local branch, or you can use `git pull` to fetch and merge into the currently checked out branch in one step.

The former option gives you a little more control about which remote branches to merge and keeps your local branches intact until you are ready to merge.

Since we'll be working as a team and making changes in our local repositories we'll need some basics about how merging works.

Let's say you've been working in a feature branch for a few days. Before your created your feature branch you checked out master and ran `git pull` to make sure master was up to date with the remote origin repository. You then created your feature branch and started working. While you were working in your local feature branch some changes were checked into master. You might want to get those changes and merge them into your feature branch before you push your branch up to github.

```bash
$ git fetch # retrieve remote changes for all branches without merging them
$ git merge origin/master
```

If there any merge conflicts between your code and the current version of origin/master you'll be shown what the conflicts are and be prompted to resolve them.

It really isn't necessary to do this unless someone committed code that you need to complete your feature. Your changes can be merged into master when you complete your changes and submit your pull request and any conflicts can be resolved then. When you first create a new feature branch you should definitely be starting that branch from an up to date copy of master.
