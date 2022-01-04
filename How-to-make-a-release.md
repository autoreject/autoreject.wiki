
# Start a new PR, preparing a release

- edit version in `__init__.py` ... we use `X.Y`, ... and `X.Y.dev0` for development versions
- add a line to the `html_context["versions_dropdown"]` dictionary in the `doc/conf.py` file reflecting a new release
- edit `whats_new.rst` according to the schema that was used for previous releases (changelog, bug, api)
    - for releases, we also add an authors section (this is not present for the "current" section)
    - run `git shortlog v0.1..HEAD --summary --numbered --email` (replace the version tag to the most recent version) to find 
contributor names for this release
    - if necessary, update the `.mailmap` file at this point, so that each author/contributor has one identity (name+email), instead of several
    - manually add authors who have done a lot of work (reviewing, advising, ...) but don't show up in the shortlog because they did not submit PRs
    - Then order the names alphabetically and add to the last section of the version-to-be-released's changelog
- merge the PR into main using SQUASH and merge ... the release PR should be a single commit

# Test the software
- from your PR branch first run `pip install -e .` and then `make` and `make build-doc` and assert that all runs without errors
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

- from main, branch off a `maint/0.2` branch (or whatever the version-to-be-released is)
- push the `maint/0.2` branch to upstream
- build the docs from this `maint/0.2` branch (everything should work because we checked it in the steps before), using `make build-docs`, resulting in contents in the `doc/_build/html` folder.
- on the `gh-pages` branch:
    - add a new folder `v0.2` where you put the contents of `doc/_build/html`
    - replace the contents of the `stable` folder with the contents of `doc/_build/html`
    - this is effectively duplicating the `doc/_build/html` contents, but that's okay, and we want that (see [wiki entry on docs](https://github.com/mne-tools/mne-bids/wiki/Explanation-of-Documentation-Setup))
    - push all of this, so that it's upstream in mne-tools's `gh-pages` branch

# Push to PyPI (needs admin access)
- run `twine upload dist/*` to upload to pypi

# Finalize the release
- make an annotated tag for the version: `git tag -a -m "v0.2" v0.2 upstream/main`
- push the tag to GitHub: `git push upstream v0.2`
- use the GitHub feature "Releases" to make a new release on the newly pushed tag, e.g. `v0.2`. Use `v0.2` for all fields (version number, name, description), otherwise they get auto-populated with annoying things.
- close milestone and project on GitHub ... open new milestone and project for next version, in case you did not do so already
- increment the version in `__init__.py` and append `.dev0`. E.g., after releasing `v0.2`, the `__version__` variable in `__init__.py` should be `0.2`. Now after the release it should be changed to `0.3.dev0` because this is the development version of `v0.3`
- add a `current` section to the changelog `whats_new.rst`