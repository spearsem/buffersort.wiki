When working in a master-only model:

1. Update version numbers in `meta.yaml` and `setup.py`.

2. Create a tag from the appropriate commit, with tag number referencing the updated version.

3. Push the tag, and observe that travis-ci tests all pass.

4. Push the commit to head of master

5. Re-package the repo for PyPI:

    ```bash
    python setup.py register -r pypi
    python setup.py sdist upload -r pypi
    ```

6. Build for `conda` and upload to Anaconda.org
    ```bash
    conda build info # Where info is the info/ dir in package.
    anaconda login
    # Use anaconda upload command printed from completion of conda build.
   ```

7. Build again with `conda` and specify the Python 3 version of the build:
    ```bash
    conda build --python 3.5 info
    anaconda login
    # Use anaconda upload command printed from completion of conda build.
   ```
