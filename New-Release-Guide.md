The following guide will aid future maintainers in drafting a new release.

* Start by creating a new release branch off of `wip` using the following naming conventions `release/X.X.X`.
* Create a pull request to both `master` and `wip`.
* Make commits and verify the build status is passing.
* When the branch is complete and fully tested run `grunt deploy` and commit any modified resources.
* Move the newly built package in the `dist` directory outside of the repos root, this package is for later updating the `gh-pages` branch.
* Merge both pull requests to `master` and `wip`.
* Tag a new release.
* Checkout the `gh-pages` branch and replace the old `dist/envato-market.zip` with the new one you built earlier.
* Update the `dist/update-check.json` file with the new version number and make text changes if needed.
* Commit your updates to the `gh-pages` branch and push.