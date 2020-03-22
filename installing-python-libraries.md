# Installing Python Packages

Python has been around for more than twenty years now and in that time there
have been multiple options for installing external libraries.

Python comes with a large and versitile [standard library](python-standard-library)
but there are many third party libraries that are very useful. One example that
we'll use in the alien_invasion project is pygame.

The defacto method of installing external libraries in python3 is using pip.
The pip tool downloads and installs packages from the [python package index](https://pypi.org)
and also allows you to configure other installation sources.

Some older tools also exist such as homebrew. Linux distributions frequently host
native packages for various python libraries so you can install those using your
distribution's package manager. We'll focus on using pip here.

Depending on your installation pip may be available as pip3. It may or may not
be available on your system's path. On my installation pip is not available on
the system path so pip is not available to me unless I create a virtual env.

Generally speaking if I need a python module to be available system wide I'll
install it using my system's package manager and if I need it for a specific python
project I'll use pip to install the library into a virtual environment.

## Calling pip

By this time you should have an activated virtual env for python3 and you should
be able to call pip for python3 with either the pip or the pip3 commands. If
your venv isn't activated you might have pip available under another command
such as `python-pip`, `python3-pip`, `pip3` or something else. Installing pip
packages system wide isn't a good idea so if you are using pip to install a
package outside of a venv you should consider using the --user flag to install
the package in your user profile only. This isn't needed if you're in a venv.

```bash
(venv) $ pip --version
pip 20.0.2 from /home/user/thundercats-py/alien_invasion/venv/lib/python3.8/site-packages/pip (python 3.8)
```

The pip command has a number of different subcommands that can be used to manage
installed python libraries. Here are some of the more useful examples:
* `pip install <package_name>` will install the requested package.
  * `-U, --upgrade` will update the requested package if it's already installed.
  * `-r, --requirement <file>` will install all the packages listed in the specified file, i.e. requirements.txt
  * `-e, --editable <path>` will create an editable install of a local source package. Useful for testing changes.
* `pip uninstall <package_name>` will remove the indicated package.
* `pip list` will show you what packages are installed.
* `pip search <search_term>` will show you PyPI packages that match your search_term.
* `pip freeze` will generate a list of installed packages that can be put into a requirements.txt file.
  * `pip freeze > requirements.txt` will write the output of pip freeze to requirements.txt

For now let's get pygame installed into your venv for alien_invasion:

```bash
(venv) $ pip install pygame
```

Pygame has some system dependencies so if you have any problems getting it
installed you might need to make sure some system packages are available. If
anyone runs into those sorts of issues and would like to document how they got
around them please edit this article with what you learned.
