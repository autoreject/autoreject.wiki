# Start a new PR, preparing a release

- edit version in `__init__.py` ... we use semantic-versioning inspired versionin `X.Y.Z` (where `.Z` is dropped from the version if it would be `0`, i.e., `0.2.0` is just `0.2`), ... and `X.Y.devX` for development versions (where `X` stands for an integer 0, 1, ...)
- add a line to `doc/_static/versions.json` reflecting a new release
- edit `whats_new.rst` according to the schema that was used for previous releases (changelog, bug, api)
- merge the PR into master using SQUASH and merge ... the release PR should be a single commit

# Test the software

- from your PR branch first run `pip install -e .[test,doc]` and then `make` and `make doc-plot` and assert that all runs without errors
- inspect the built docs for errors

# Prepare for pushing to PyPI

- run `pip install -U setuptools wheel twine` to prepare for building the dist
- run `python setup.py sdist bdist_wheel` ... build the dist
- Upload to test-pypi:
    - upload to test-pypi `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
    - inspect it
    - test it via `pip install --extra-index-url=https://test.pypi.org/simple/ mne-bids`
        - you might want to do this install in a separate environment
        - the `-vvv` flag and `--no-cache-dir` flag might come in handy if it is not working as expected

# Prepare stable docs

- from master, branch off a `maint/0.2` branch (or whatever the version-to-be-released is; **however** do not make a new branch for `patch` releases such as `0.2.1` ... simply push to the already existing `maint/0.2` branch in this case, in this example)
- push the `maint/0.2` branch to upstream
- build the docs from this `maint/0.2` branch (everything should work because we checked it in the steps before), using `make doc-plot`, resulting in contents in the `doc/_build/html` folder.
- on the `master` branch in **this different repo**: https://github.com/autoreject/autoreject.github.io
    - add a new folder `v0.2` where you put the contents of `doc/_build/html`
        - **NOTE** `v0.2` reflects the version-to-be-released. However, if only a patch version is to be released (e.g., `0.2.1`), then
          do **not** create a new folder, and instead just use the already existing folder for the steps below (in this example `v0.2`)
    - replace the contents of the `stable` folder with the contents of `doc/_build/html`
    - this is effectively duplicating the `doc/_build/html` contents, but that's okay, and we want that
    - push all of this, so that it's upstream in autorejects's `master` branch of the `autoreject.github.io` repo

# Push to PyPI (needs admin access)

- This is done automatically via a GitHub action (see [here](https://github.com/autoreject/autoreject/blob/master/.github/workflows/python-publish.yml)) once you create a GitHub release (see below).

# Finalize the release

- make an annotated tag for the version: `git tag -a -m "v0.2" v0.2 upstream/master`
- push the tag to GitHub: `git push upstream v0.2`
- use the GitHub feature "Releases" to make a new release on the newly pushed tag, e.g. `v0.2`. Use `v0.2` for the version number and name fields, and draft an appropriate description (or auto-generate it via the GitHub feature).
- close milestone and project on GitHub ... open new milestone and project for next version, in case you did not do so already
- increment the version in `__init__.py` and append `.dev0`. E.g., after releasing `v0.2`, the `__version__` variable in `__init__.py` should be `0.2`. Now after the release it should be changed to `0.3.dev0` because this is the development version of `v0.3`
    - NOTE: If you released `v0.2.1`, you should change the version to `0.3.dev1`, because the `0.3.dev0` version was already used after releasing `0.2` and before releasing `v0.2.1`
- add a new section to the changelog `whats_new.rst` saying `0.3 (unreleased)`, to reflect the development version changelog (this only applies when you *didn't* release a patch version. Because if you did, that section will already be present.)