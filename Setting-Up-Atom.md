* Download and install [Atom](https://atom.io/)
* Install the following packages:
    * [`editorconfig`](https://atom.io/packages/editorconfig) - Helps developers maintain consistent coding styles between different editors
    * [`linter`](https://atom.io/packages/linter) - A Base Linter with Cow Powers
    * [`linter-eslint`](https://atom.io/packages/linter-eslint) - Lint JavaScript on the fly, using ESLint
    * [`linter-jscs`](https://atom.io/packages/linter-jscs) - Linter plugin for JavaScript, using JSCS
    * [`jscs-fixer`](https://atom.io/packages/jscs-fixer) - Atom package to run jscs --fix on your scripts
    * [`react`](https://atom.io/packages/react) - React.js (JSX) language support, indentation, snippets, auto completion, reformatting

### Formatting Setup

#### JSCS

Many of the projects using JSCS will already have formatting setup as part of their gulp tasks. Just running `gulp format` in these projects will format your code. If you want to autofix jscs errors inside of Atom you can use the `jscs-fixer` package.

You can invoke the `Jscs Fixer: Fix` command via the Command Palette (cmd-shift-p) or the `ctrl-shift-j` hotkey.

#### .editorconfig

* Copy the [`.editorconfig`](https://github.com/LeanKit-Labs/touchstone/blob/master/.editorconfig) file from the touchstone repo to the root of where you store your git repositories. (EditorConfig will check each parent directory until it finds an `.editorconfig` file.)

### Which `.eslintrc` Should I Use?!

We have created a custom set of ESLint rules for Leankit in the [`eslint-config-leankit`](https://github.com/LeanKit-Labs/eslint-config-leankit) repository. You can reference its [README](https://github.com/LeanKit-Labs/eslint-config-leankit/blob/master/README.md) for more details and examples, but the **TLDR;** is...

* `"extends": "leankit"` if you have ES5 content
* `"extends": "leankit/tests"` if you are in a test folder
* `"extends": "leankit/es6"` if you are in a folder using babel
* `"extends": "leankit/react"` if you are in a folder containing react components

**NOTE**: You can extend multiple endpoints (example: `"extends": [ "leankit/es6", "leankit/react" ]`)

### Which `.jscsrc` Should I Use?!

If your project involves web assets, you typically want `.jscsrc` files from the `webclient` directory. Which one you use depends on if you have es6 code or plan to support JSX. Chose the relevant one for your project.

#### Notable Packages

* [`atom-beautify`](https://atom.io/packages/atom-beautify) - Beautify HTML, CSS, JavaScript, PHP, Python, Ruby, Java, C, C++, C#, Objective-C, CoffeeScript, TypeScript, and SQL in Atom
* [`atom-css-comb`](https://atom.io/packages/atom-css-comb) - CSScomb is a coding style formatter for CSS (LESS|SASS|SCSS). You can easily write your own configuration to make your style sheets beautiful and consistent.
* [`caniuse`](https://atom.io/packages/caniuse) - Quick access to the caniuse.com support tables.
* [`easy-motion-redux`](https://atom.io/packages/easy-motion-redux) - MovementSpeed++. Jump to any word in your current view super fast. (redux)
* [`emmet`](https://atom.io/packages/emmet) - Emmet – the essential tool for web developers
* [`jsformat`](https://atom.io/packages/jsformat) - javascript formatting for the atom text editor
* [`git-blame`](https://atom.io/packages/git-blame) - Toggle git-blame annotations in the gutter of atom editor.
* [`git-plus`](https://atom.io/packages/git-plus) - Do git things without the terminal
* [`git-time-machine`](https://atom.io/packages/git-time-machine) - Visually interact with git commit history for a file
* [`maybs-quit`](https://atom.io/packages/maybs-quit) - Quitting shouldn't be so easy. Modal confirmation dialogs are annoying, so why not show a quick panel instead?
* [`merge-conflicts`](https://atom.io/packages/merge-conflicts) - Resolve git conflicts within Atom
* [`open-in-browser`](https://atom.io/packages/open-in-browser) - Simple Package to open file in default Browser
* [`pigments`](https://atom.io/packages/pigments) - A package to display colors in project and files.
* [`react-snippets`](https://atom.io/packages/react-snippets) - Atom Snippets for React, React Router and Flux
* [`sort-lines`](https://atom.io/packages/sort-lines) - Sorts your lines. Never gets tired.
* [`tabs-to-spaces`](https://atom.io/packages/tabs-to-spaces) - Provides the ability to convert between leading tabs and spaces in a document
* [`terminal-plus`](https://atom.io/packages/terminal-plus) - A terminal package for Atom, complete with themes and more.
* [`vim-mode`](https://atom.io/packages/vim-mode) - Add vim modal control 
* [`vim-surround`](https://atom.io/packages/vim-surround) - vim-surround for Atom!
