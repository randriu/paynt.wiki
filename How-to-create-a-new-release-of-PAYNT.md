# How to create a new release of PAYNT

This page serves as a tutorial and reminder for the maintainers of PAYNT on how to create releases.

After the master branch reaches a point where we want to make a new release and all of the CI workflows are green, follow these steps to create a new release of PAYNT:
1. bump the version in `paynt/_version.py` and `payntbind/lib/payntbind/_version.py` files to the desired version and push it to master
2. merge `master` branch to the `stable` branch
3. in the `pyproject.toml` file fix version of `stormpy` and `pybind11` in both the build and install dependencies to the desired version
4. create a tag that matches the version from step 1 (i.e. if in step 1 the version was set as 0.3.2 create tag v0.3.2) on the commit that fixed the dependency version as described in step 3.
5. push the tag to the repository

After the tag is pushed, the workflow that builds new Docker images and wheels will run and new version of PAYNT will be pushed to both dockerhub and pypi

## Creating a test release

If you want to test building wheels you can run the workflow `Test building wheel and upload to TestPyPI` manually from the [Actions](https://github.com/randriu/synthesis/actions) page.

Note that if you want to create non-release wheels, for example, when you want to share a new version of PAYNT with a user, you can run the `Build wheels` workflow.