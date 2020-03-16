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