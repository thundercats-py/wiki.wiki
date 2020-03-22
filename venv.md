# Virtual Environments for Python (venv)

## What is venv

See this [article](https://docs.python.org/3/library/venv.html) on python.org
for all the technical details you could ever want about how to use venv, or
continue reading for a tldr.

A virtual environment in python is a self contained installation of python3
with all of the packages needed for development of a particular program. This
allows you to install python packages from pip into the venv without affecting
the rest of your system. This is especially useful if you might be working on
multiple projects that depend on different versions of the same package.

The venv module is included by default with python3.3 and later. If you have an
earlier version of python3 it's seriously time to update, but there are similar
solutions available.

To create a virtual envirionment the command is:
Linux/MacOS?
```bash
$ python3 -m venv /path/to/my_venv
```

Windows
```msdos
c:\python3.8.exe -m venv c:\path\to\my_venv
```

In the -m venv tells Python it's calling the venv module to create a venv folder
at the path provided. I like to put my venv folder in the root of my project.
Some prefer to have the venv folder and the project folder at the same level.
In either case you will need to activate the venv to make it available.

Linux/MacOS?
```bash
$ source <venv>/bin/activate
(venv) $
```

Windows
cmd.exe:
```msdos
C:\> <venv>\Scripts\activate.bat
(venv) C:\>
```

PowerShell: (might need to set script execution policy)
```powershell
PS C:\> <venv>\Scripts\Activate.ps1
(venv) PS C:\>
```

On linux you can verify that the path now points to the venv version of python
by using the `which` command.
```bash
(venv) $ which python3
/home/benjamin/thundercats-py/alien_invasion/venv/bin/python3
```

Also noteworthy is that by calling the venv module with python3 it placed the
python3 executable binary in <venv>/bin/ as python, so if you call python
without a version number while the virtual environment is activated you will
launch python3.

```bash
(venv) $ python --version
Python 3.8.2
```

It's probably still a good idea to stay in the habbit of typing python3, however.

Now that you've got a working venv set up you can move on to
[how to install packages with pip](installing-python-libraries).
