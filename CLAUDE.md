# snowcrypt

## Tests and formatting
- Run `pytest src/tests/ -v`.
- CI rejects any autopep8 diff. Check with `autopep8 --recursive --diff --aggressive --aggressive .` (must print nothing).

## Releasing to PyPI
Publishing is automated with PyPI Trusted Publishing (OIDC). No token is stored anywhere.
The workflow is `.github/workflows/publish.yml`. The PyPI publisher is bound to owner `snowskeleton`, repo `snowcrypt`, workflow `publish.yml`, environment `pypi`. Renaming any of these breaks publishing.

Steps:
1. Merge the change to `main` and confirm tests and the autopep8 check pass.
2. Bump `__version__` in `src/snowcrypt/_version.py`. Format is `X.Y.Z-N`, e.g. `0.2.2-0`. PyPI shows it as `X.Y.Z.postN`.
3. Commit as `pypi version X.Y.Z-N` and push to `main`.
4. Tag the commit `vX.Y.Z` and push the tag: `git tag -a vX.Y.Z -m "X.Y.Z-N" && git push origin vX.Y.Z`.
5. The tag push runs the workflow: test, build, publish. Watch it with `gh run watch`.
6. Verify: `curl -s https://pypi.org/pypi/snowcrypt/json` shows the new version.

Notes:
- The tag only triggers the workflow if the workflow file exists at the tagged commit.
- To publish without a new tag, run the workflow manually: `gh workflow run publish.yml --ref main`.
- PyPI rejects re-uploading an existing version. Bump `_version.py` for every release.
- Do not use `python setup.py publish` (local twine upload) anymore.
