The documentation requires trackpy and trackpy-examples. The repos are expected to be next to each other, stored in the same directory.

## Requirements

    pip install sphinx_bootstrap_theme

## Building the docs

The first time only, you must create a branch called `gh-pages`.

    git checkout -b gh-pages

Then checkout whatever branch you wish to build the docs from.

From the directory `trackpy/doc`,

    make notebooks
    make html

## Uploading the docs

You can upload from any branch. Make sure that branch is clean (nothing uncommitted). Then, from the directory `trackpy/doc`,

    make gh-pages

This will delete the files built by the commands above, and it will leave you in the branch called `gh-pages`.