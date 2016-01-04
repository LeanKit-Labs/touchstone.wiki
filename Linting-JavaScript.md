**Prerequisites**
* [Setting Up Sublime Text 3](Setting-Up-Sublime-Text-3)
* [Setting Up GitHub Atom](Setting-Up-GitHub-Atom)
* [Setting Up Visual Studio](Setting-Up-Visual-Studio-2013)

Under `linting/JavaScript` in this repo, there are four folders: `node`, `specs`, `webclient` and `VisualStudio`. Each one contains an `.eslintrc` file tuned for those specific cases (specs should work for our mocha + should tests in both node and browser). These eslint configurations are the standard - please do not alter them locally within a project. All PRs will be linted (this will eventually be automatic), so changing a setting locally will likely result in a rejected PR.

The prerequisites above have their own prerequisites as well. If you've set them up properly, then putting these .eslintrc's in the proper place in your project is all you need to do.

