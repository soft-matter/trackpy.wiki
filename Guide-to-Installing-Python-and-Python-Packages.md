## Quick Guide

### Installing the Python "Scientific Stack"

1. Download [Anaconda](https://store.continuum.io/cshop/anaconda/), a free installer for that includes Python and all the common scientific packages. It installs like any other program on Windows, OSX, or Linux.
2. Double-click "IPython Notebook." You're up and running!

### Installing Special Packages

If you need any special packages not included in Anaconda -- including, for example, trackpy -- open up an IPython notebook. First try:

    !conda install name_of_package

If that fails, instead type:

    !pip install name_of_package

As always in an IPython notebook, press hold down Shift and press Enter to execute the command.

Incidentally, the exclamation points at the front of each line tell IPython to send those commands directly to the computer -- not to Python itself. You can run those commands outside IPython in a Command Prompt (Windows) or Terminal (Mac). If you do, you must omit the exclamation mark.

## What is conda, and what is pip?

PyPI, the [Python Package Index](pypi.python.org/), is a collection of every public Python package. The `pip` command connects to PyPI online, finds the package by name, downloads the source code, and tries to install it.

The conda project aims to make installation faster and more reliable than pip. It is maintained by the same people who distribute the Anaconda installer.

Conda downloads and installs ready-to-use packages specific to whatever operating system you are using. (In technical terms, these are *precompiled binaries*.) Not every package is available through conda yet, but it's always worth trying `conda` first. It's always faster than `pip`, it's more user-friendly, and it's much less error-prone.

## How do I upgrade?

To upgrade to the latest released version of a project try:

    !conda update name_of_project

and, if that fails,

    !pip install --upgrade name_of_project

Again, the exclamations points are only necessary if you run these commands from Python. If you are working from a Command Prompt (Terminal), omit them.

## How do get updates before they are released? (And why would I want to?)

Sometimes you may want a feature that hasn't been released yet. Some projects wait many months between official releases, and so you might decide to work with the very latest draft of their code. It's not as guaranteed to be stable, but most projects have safeguards and tests to avoid breaking their code at any point.

If you want the latest draft (a.k.a. "development version" or "master") you'll need to tell pip to get that specific version of the code, usually from a website like github where projects keep their source code. (Generally, conda does not keep recipes for building unreleased code, so it can't help in this case.)

A typical command looks like:

    !pip install --upgrade http://github.com/organization_or_user_name/project_name/zipball/master

And here are some examples.

    !pip install --upgrade http://github.com/matplotlib/matplotlib/zipball/master
    !pip install --upgrade http://github.com/soft-matter/trackpy/zipball/master

For more advanced users, if you intend to edit the source code yourself, you should use a command like:

    !pip install -e git+https://github.com/soft-matter/trackpy.git