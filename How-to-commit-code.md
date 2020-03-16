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