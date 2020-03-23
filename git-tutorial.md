# Installing git

On Linux you can install git using your native package manager, for example:
`apt-get install git` or `dnf install git`. On windows you should probably use
[Git for Windows](https://gitforwindows.org). Git for windows will install some
useful tools like a bash environment. There are some other options for using
git on windows and you're free to use whatever works best for you.


# Getting Started

If you've never used git before you'll need to run the following two commands to configure your global user settings. If you don't do this git will complain that you can't push code up to github without first doing these steps.

```bash
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

Whatever you type here will be attached to your git commits and lets everyone know who made your changes.

# Cloning a repository

On github browse to the repository you want to clone.

e.g. [https://github.com/thundercats-py/alien_invasion](https://github.com/thundercats-py/alien_invasion)

On the main page of the repository you should see a green button on the right that says Clone or download with a dropdown arrow.

If you hit that button you'll have a choice of cloning with ssh or https. If you have ssh keys configured you should use the ssh option. Otherwise use https.

If you install git for windows you should have a git bash command prompt available. Open that and change directories to the location where you would like to clone the repository. The folder will be created for you.

The full command to clone the repository with ssh would be:

`git clone git@github.com:thundercats-py/alien_invasion.git`

Git will connect to github using your ssh keys to download the repository into the alien_invasion folder.

If you haven't configured ssh you can clone using https, however you'll have to type your github password every time you try to push.

`git clone https://github.com/thundercats-py/alien_invasion.git`

# Working with branches

When you first clone a repository git will put you in the master branch. CD into the repository and run git status to see that is the case:

```bash
$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
$
```

We won't be doing any work directly in the master branch, but we will use it as the starting point for any feature branches we create. To create a new branch from master you can create a branch with 'git branch <branch_name>` and then change to that branch with `git checkout <branch_name>`. Or you can use a shortcut to do both at the same time with `git checkout -b <branch_name>`. If you use the first two commands remember that creating a new branch with git branch doesn't move you to the new branch until you check it out with git checkout so any changes you make are still happening in master.

```bash
$ git checkout -b new_branch
Switched to a new branch 'new_branch'
$ git status
On branch new_branch
nothing to commit, working tree clean
$
```

Now you can make changes to the code without affecting the master branch. When you're done making changes you can stage, commit, and push them up to github. Once your branch is on github you can submit a pull request and if the team likes your changes they can be merged into master.

# How to commit changes

You've figured out how to clone the repository and you've made a new branch for your code to live in and started writing code in a file called example.py. Now it's time to stage your code changes and commit it to your branch. This moves the code into the git file structure and lets git manage those files.

First check that git sees the new file you made:

```bash
$ git status
On branch new_branch
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	example.py

nothing added to commit but untracked files present (use "git add" to track)
```
You can stage the example.py file to be part of your next commit with 'git add example.py' or you can stage all unstaged files with `git add .`

```bash
$ git add example.py
$ git status
On branch new_branch
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   example.py
```

example.py is now staged and will be part of your next commit. If you have more changes to make before committing you can make them now, but keep in mind if you change example.py again you'll need to stage it again.

If you're done making changes and all new and changed files are staged it's time to commit. If you type `git commit` without any other arguments a text editor will open up and you can create a detailed commit message. This is your chance to tell your team mates what changes you made. It's a good idea to write detailed commit messages. Usually your first line should be brief and subsequent lines can be longer. If your change was simple and you can explain it in a few words you can include a short commit message without opening the editor by using the command `git commit -m "This is my commit message"` Anything in quotes after the -m flag will be saved as your commit message.

```bash
$ git commit -m "Created example.py. Prints Hello World!"
[new_branch 06e3afb] Created example.py. Prints Hello World!
 1 file changed, 1 insertion(+)
 create mode 100644 example.py
```

You can stage and commit in one step by using the -a flag with `git commit -a`. You can either include -m to leave a commit message or leave it off and type one into the text editor.

# Pushing commits to github

If you haven't already got git working over ssh you may want to see the [ssh keys](ssh keys) article before following this section.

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

# Submitting pull requests

*ToDo*

# Updating your local repository from github

Your local repository is a clone of the remote github repo, but it doesn't automatically include changes that are being pushed to github by other users. To update your local repository with those changes you need to pull or fetch those changes.

You have two choices here, you can use `git fetch` to retrieve all changes in any configured remote branches and then use `git merge` to merge a remote branch into a local branch. Alternatively you can use `git pull` to fetch and merge into the currently checked out branch in one step.

The former option gives you a little more control about which remote branches to merge and keeps your local branches intact until you are ready to merge.

Since we'll be working as a team and making changes in our local repositories we'll need some basics about how merging works.

Let's say you've been working in a feature branch for a few days. Before your created your feature branch you checked out master and ran `git pull` to make sure master was up to date with the remote origin repository. You then created your feature branch and started working. While you were working in your local feature branch some changes were checked into master. You might want to get those changes and merge them into your feature branch before you push your branch up to github.

```bash
$ git fetch # retrieve remote changes for all branches without merging them
$ git merge origin/master
```

If there any merge conflicts between your code and the current version of origin/master you'll be shown what the conflicts are and be prompted to resolve them.

It really isn't necessary to do this unless someone committed code that you need to complete your feature. Your changes can be merged into master when you complete your changes and submit your pull request and any conflicts can be resolved then. When you first create a new feature branch you should definitely be starting that branch from an up to date copy of master.
