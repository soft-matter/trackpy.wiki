* Make sure all issues tagged with the release's milestone are closed or moved to a future milestone.
* Make sure dependencies listed in `setup.py` are up to date, including their minimum versions.
* Tag a release candidate like `git tag v0.0.0rc1`.
* Push the tags to the `soft-matter/trackpy` repo.

  `git push upstream --tags`

* Reinstall trackpy locally to ensure that the version number is updated by versioneer.

  `python setup.py develop`

* Register the new version on PyPI. (This is not always necessary.)

  `pip setup.py register`

* Upload the source distribution, compressed as zip and as tarball.

  `python setup.py sdist upload --formats=zip,gztar

* Update the conda recipe. You will need to change the `source` block in `meta.yml` and possibly the `requirements` block as well.

* Create conda builds for various versions of python and numpy.
  
  `conda build . --python=2.7 --numpy=1.8`

  `conda build . --python=3.4 --numpy=3.3`

  etc.

* Upload the conda builds to the binstar.org/soft-matter

   `binstar upload name-of-archived-binary-file -u soft-matter`