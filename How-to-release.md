How to create Releases

## preparations
- make sure CHANGELOG.md is up to date and enter current date to the release version

## Git(hub) tag
- tag the current master version on GitHub
  - name the release tag according to the version released
  - add the changes/release notes of the current version into the description
- wait for all Github Actions to finish

## conda release
- go to https://anaconda.org/BAMwelding/weldx/files
- look for latest version build
- edit the labels for this build and add the `main` label
- package should now be available on the conda channel

## pypi release
https://packaging.python.org/tutorials/packaging-projects/
### build package
```
python setup.py sdist bdist_wheel
```
### release on test.pypi.org
```
python -m twine upload --repository testpypi dist/*
```
Check the release
### release on pypi.org
```
python -m twine upload --repository pypi dist/*
```