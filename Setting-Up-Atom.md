* Download and install [Atom](https://atom.io/)
* Install the following packages:
    * atom-beautify
    * editorconfig
    * jsformat
    * linter
    * linter-eslint
    * linter-jscs
    * jscs-fixer
    * react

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

**NOTE**: You can extend multiple enpoints (example: `"extends": [ "leankit/es6", "leankit/react" ]`)

### Which `.jscsrc` Should I Use?!

If your project involves web assets, you typically want `.jscsrc` files from the `webclient` directory. Which one you use depends on if you have es6 code or plan to support JSX. Chose the relevant one for your project.

#### Notable Packages

* atom-css-comb
* caniuse
* easy-motion-redux
* emmet
* git-blame
* git-plus
* git-time-machine
* maybs-quit
* merge-conflicts
* pigments
* react-snippets
* sort-lines
* tabs-to-spaces
* terminal-plus
* vim-mode
* vim-surround
