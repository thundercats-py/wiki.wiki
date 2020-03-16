When you first clone a repository git will put you in the master branch. CD into the repository and run git status to see that is the case:

```bash
{benjamin@svartalfheim:alien_invasion} $ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
{benjamin@svartalfheim:alien_invasion} $ 
```

We won't be doing any work directly in the master branch, but we will use it as the starting point for any feature branches we create. To create a new branch from master you can create a branch with 'git branch <branch_name>` and then change to that branch with `git checkout <branch_name>`. Or you can use a shortcut to do both at the same time with `git checkout -b <branch_name>`. If you use the first two commands remember that creating a new branch with git branch doesn't move you to the new branch until you check it out with git checkout so any changes you make are still happening in master.

```bash
{benjamin@svartalfheim:alien_invasion} $ git checkout -b new_branch
Switched to a new branch 'new_branch'
{benjamin@svartalfheim:alien_invasion} $ git status
On branch new_branch
nothing to commit, working tree clean
{benjamin@svartalfheim:alien_invasion} $ 
```

Now you can make changes to the code without affecting the master branch. When you're done making changes you can stage, commit, and push them up to github. Once your branch is on github you can submit a pull request and if the team likes your changes they can be merged into master.
