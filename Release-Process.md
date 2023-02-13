This tutorial/walkthrough follows on from the content on [Contributing](https://github.com/TrystanScottLambert/pyFoF/wiki/Contributing). Please make sure you are familiar with the content on that page including the Review Process mentioned, so as to effectively understand the content below and processes involved with 1) testing your changes in the development (dev) branch and subsequent published test package in Test PyPI. This Release Process document will be structured into two main sections, namely,

1. How to test changes in the development (dev) branch before creating a new release.
2. How to tag your main changes, features, bug-fixes and deployments for release.
3. How to create a new release when ready to deploy a new package on the main branch to PyPI.

Examples from previous deployments will be provided as references of best practice and how to proceed in various situations.

# Test Development Changes

Our first section here is fairly straightforward. Process-wise, as a best practice, we want to make sure that before publishing a new official release of our package to PyPI, which may or may not contain breaking changes, we would be wise to test the deployment of this package in the development (dev) branch. This workflow has been automated, such that any pull-requests properly earmarked for deployment to Test PyPI will be deployed there such that users can test deployment, installation and loading of the package locally on their machines.

The general steps, automated and manual, include:

1. Creating a pull-request from a feature or bug-fix branch to the dev branch.
2. Pass tests and the review process
3. Increment the package version number in the pyproject.toml file to allow publishing to Test PyPI (and later to PyPI) 
4. Merge the pull-request in to the dev branch
5. Monitor test and deployment workflow for the dev branch for any failures as they happen, then address them accordingly.
6. Test the package by installing it from Test PyPI and running tests locally (optional)

## Creating, Testing, Reviewing a New PR

Create a new pull-request as described in the first section on content on [Contributing](https://github.com/TrystanScottLambert/pyFoF/wiki/Contributing). Then, await tests to pass - this can be monitored either in the pull-request itself, or more detailed via logs in the specific tests, either by navigating to them via the pull-request or by heading to the Actions page of the repository and checking the pipeline linked to your pull-request/branch. If any tests present failures, address them by checking for the specific warnings/errors thrown in the job as described. Push new commits to the branch and the pull-request will automatically refresh and run new tests on the new changes. An example passing workflow is available here, and an example failing workflow is available here.

Once a pull-request has passed all tests, and once it has passed the review process, it is now possible to merge the branch into development (dev). However, one important step needs to be followed first to ensure proper deployment of the changes in the dev branch to Test PyPI is to make sure the package version number is properly incremented or bumped so as to create a new version or test release in Test PyPI. 



