# Where to get it?

If you're on Mac or Linux you probably already have it. Future versions of
windows will be including Python by default as well.

You might already have python3 installed. Try typing `python3 --version` at the
terminal prompt and see what version comes back. The current version of python3
is 3.8.2 as of 2020-03-22, but any version of python3 should be acceptable. Python 3.6 has some
useful additions that are nice to have so if you have an earlier version it
might be a good idea to try installing something newer.

## Linux

It's recommended that you install python using your distribution's package
manager. Most linux distributions preinstall Python2 and Python3 with python2
phasing out now that it's reached end of life.

Python2 is typically still mapped to the command `python` while Python3 uses the
command `python3`. If you happen  to have more than one version of python3
installed there might be multiple version executable binaries available. Make
sure you use the command python3 and not python2.

Debian/Ubuntu/Mint:
```bash
$ sudo apt-get install python3
```
Note: In the current stable release of Debian the python package still installs
Python 2.7 so make sure to install the python3 package.

Fedora/CentOS/RedHat
```bash
$ sudo dnf install python3
```
Note: Older versions of these OSes use yum instead of dnf.

Arch/Manjaro
```bash
$ sudo pacman -S python3
```

## MacOS

You can download the latest version of Python for Mac [here](https://www.python.org/downloads/mac-osx/).

## Windows

You can download the latest version of Python for windows [here](https://www.python.org/downloads/windows/).

Alternatively, you can use windows subsystem for linux to use the linux version
of python. Working in a linux environment has several advantages, but it doesn't
officially support graphical software so you would likely still need to use the
windows version of python unless you want to try installing an x server on your
system.

I still recommend having wsl as an option since the tools included with linux
will help out in a lot of other areas. See
[this link](https://docs.microsoft.com/en-us/windows/wsl/install-win10) for more
information about installing WSL. I would recommend using Debian.
