**Prerequisites**
* [Setting Up Sublime Text 3](Setting-Up-Sublime-Text-3)
* [Setting Up Visual Studio](Setting-Up-Visual-Studio-2013)

Under `linting/JavaScript` in this repo, there are four folders: `node`, `specs`, `webclient` and `VisualStudio`. Each one contains a `.jshintrc` file tuned for those specific cases (specs should work for our mocah + should tests in both node and browser). These jshint configurations are the standard - please do not alter them locally within a project. All PRs will be linted (this will eventually be automatic), so changing a setting locally will likely result in a rejected PR.

The prerequisites above have their own prerequisites as well. If you've set them up properly, then putting these .jshintrc's in the proper place in your project is all you need to do.

###Sublime Text 3
If you're project involves web assets, you typically want the `webclient/.jshintrc` at the project root. Put the `specs/.jshintrc` file under your spec/tests folder. For directories containing Node.js code, use the `node/.jshintrc` file.

The Visual Studio `.jshintrc` file is intended to be used with the Web Essentials extension. See 
[Setting Up Visual Studio](Setting-Up-Visual-Studio-2013) for more info. In general, the .jshintrc for Visual Studio should cover any client JavaScript linting concerns. However, the `specs/.jshintrc` file should be used if tests are introduced to the .NET-based JavaScript code.
