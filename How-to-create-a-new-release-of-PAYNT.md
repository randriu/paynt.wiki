# How to create a new release of PAYNT

This page serves as a tutorial and reminder for the maintainers of PAYNT on how to create releases.

After the master branch reaches a point where we want to make a new release and all of the CI workflows are green, follow these steps to create a new release of PAYNT:

1. in the `pyproject.toml` file fix the versions of `stormpy`, `pybind11` and `scikit-build-core` in both the build and install dependencies to the desired version. These versions should be based on stormpy

2. bump the version in `paynt/_version.py` and `payntbind/lib/payntbind/_version.py` files to the desired version and push it to master

3. check that CI built PAYNT without errors and all tests passed

4. create a tag that matches the version from step 2 (i.e. if in step 2 the version was set as 0.3.2 create tag v0.3.2)
```
git tag -a vX.Y.Z -m "PAYNT version X.Y.Z"
```

5. push the tag to the repository
```
git push origin vX.Y.Z
```

After the tag is pushed a workflow will run which:
- builds new Docker images and pushes them to Docker Hub 
- builds wheels and pushes them to pypi
- merges the `master` branch to `stable`

6. unfix the dependency versions in `pyproject.toml` on the master branch for development

## Creating a test release

If you want to test building wheels you can run the workflow `Test building wheel and upload to TestPyPI` manually from the [Actions](https://github.com/randriu/synthesis/actions) page.

Note that if you want to create non-release wheels, for example, when you want to share a new version of PAYNT with a user, you can run the `Build wheels` workflow.