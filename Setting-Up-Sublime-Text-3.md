Prerequisites (be sure you've performed these steps before installing or updating ST3):
* [Install Node.js](Install-Node.js)
* [Install Global NPM Modules](Common-Global-NPM-Modules-at-LeanKit)
* If you are on Mac OSX, you need to [update launchd.conf to set your `PATH`](Update-launchd.conf-to-Set-Your-PATH)

> NOTE: If you don't have a license for ST3, talk to our infrastructure team about getting one.

* Download and install [Sublime Text 3](http://www.sublimetext.com/3)
* Install [Package Control](https://sublime.wbond.net/installation) for ST3
* Install the following packages (refer to the [Package Control docs](https://sublime.wbond.net/docs) for questions on how to use it):
    * JSCS-Formatter
    * EditorConfig
    * SublimeLinter
    * SublimeLinter-jshint
    * SublimeLinter-jsxhint
    * SublimeLinter-json
    * SublimeLinter-jscs
    * JSX


### Formatting Setup

#### JSCS

Many of the projects using JSCS will already have formatting setup as part of their gulp tasks. Just running `gulp format` in these projects will format your code. If you want to setup the JSCS-Formatter for ST3, you'll need a few steps.

First, determine your path to `node` and to `jscs`

```bash
$ which node
/Users/username/.nvm/v0.10.32/bin/node
$ which jscs
/Users/username/.nvm/v0.10.32/bin/jscs
```
_If jscs is not found, install as outlined on the [Install Global NPM Modules](Common-Global-NPM-Modules-at-LeanKit) page._

Then go to `Sublime Text > Preferences > Package Settings > JSCS-Formatter > Settings - User` and place the following code into the file:

_(Use `windows` or `linux` in place of `osx` if you are on those operating systems)_

```js
{
	"node_path": {
	  "osx": "/Users/DougN/.nvm/v0.10.32/bin/node"
	},

	"jscs_path": {
	  "osx": "/Users/DougN/.nvm/v0.10.32/bin/jscs"
	},

	"format_on_save": false
}
```

You can turn `format_on_save` to `true` but if you are in a project without a `.jscsrc` file, you'll get prompted every time to save that the file is missing.

#### .editorconfig

* Copy the [`.editorconfig`](https://github.com/LeanKit-Labs/touchstone/blob/master/.editorconfig) file from the touchstone repo to the root of where you store your git repositories. (EditorConfig will check each parent directory until it finds an `.editorconfig` file, so as long as it's above where your ST3 are stored, you should be fine.)

### Linting Setup

* Next, go to Preferences -> Package Settings -> SublimeLinter -> Settings - User
* Look for the `lint_mode` option and be sure the value is set to `"load/save"`
* Look for the `show_errors_on_save` option and make sure it's set to `true`
* Look for the `show_marks_in_minimap` option and make sure it's set to `true`
* Save and close.

#### Linting JSX

To ensure you are getting the correct linting rules applied to `.jsx` files, you must change the syntax type to `JavaScript (JSX)`.

1. Open a `.jsx` file in ST3
1. Look for the current syntax in the lower-right corner. If it reads `JavaScript (JSX)`, you can stop here
1. Click on the syntax name
1. Go to the top of the menu, and choose "Open all with current extension as... > JSX > JavaScript (JSX)"

### Which `.jshintrc` Should I Use?!

If your project involves web assets, you typically want the `webclient/.jshintrc` at the project root. Put the `specs/.jshintrc` file under your spec/tests folder. For directories containing Node.js code, use the `node/.jshintrc` file.

### Which `.jscsrc` Should I Use?!

If your project involves web assets, you typically want `.jscsrc` files from the `webclient` directory. Which one you use depends on if you have es6 code or plan to support JSX. Chose the relevant one for your project. When using the `jsx` one, be sure to add `esprima-fb` to your package.json for the project.
