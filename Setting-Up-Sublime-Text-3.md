Prerequisites (be sure you've performed these steps before installing ST3:
* [Install Node.js](Install-Node.js)
* [Install Global NPM Modules](Common-Global-NPM-Modules-at-LeanKit)
* If you are on Mac OSX, you need to [update launchd.conf to set your `PATH`](Update-launchd.conf-to-Set-Your-PATH)

> NOTE: If you don't have a license for ST3, talk to our infrastructure team about getting one.

* Download and install [Sublime Text 3](http://www.sublimetext.com/3)
* Install [Package Control](https://sublime.wbond.net/installation) for ST3
* Add the LeanKit Labs EsFormatter repository! To do so:
    * Press Command + Shift + P (or if you, as a poor soul, are on Windows, that would be Control + Shift + P) to open the Package Control menu.
    * Then type "Add Repository - then select "Package Control: Add Repository" from the options displayed.
    * At the bottom of ST3, you will see a prompt to enter the repository, paste this link in: https://github.com/LeanKit-Labs/EsFormatter (and hit enter)
    * Now continue with the steps below....
* Install the following packages (refer to the [Package Control docs](https://sublime.wbond.net/docs) for questions on how to use it):
    * EsFormatter (verify in the Package Control listing that EsFormatter shows as coming from the LeanKit-Labs repo)
    * EditorConfig
    * SublimeLinter
    * SublimeLinter-jshint
    * SublimeLinter-jsxhint
    * SublimeLinter-json

###Formatting Setup
You will need to copy and paste the contents of the [`EsFormatter.sublime-settings`](https://github.com/LeanKit-Labs/touchstone/blob/master/formatting/EsFormatter.sublime-settings) (included in the main Touchstone repo) into your local ST3 settings by doing the following:
* In Sublime Text, navigate to Preferences -> Package Settings -> EsFormatter -> Settings - User
* Copy the contents of the [`EsFormatter.sublime-settings`](https://github.com/LeanKit-Labs/touchstone/blob/master/formatting/EsFormatter.sublime-settings) file into your user settings file.
* Save and close.
* Next, copy the [`.editorconfig`](https://github.com/LeanKit-Labs/touchstone/blob/master/.editorconfig) file from the touchstone repo to the root of where you store your git repositories. (EditorConfig will check each parent directory until it finds an `.editorconfig` file, so as long as it's above where your ST3 are stored, you should be fine.)

> Important Note about ReactJS Components. Currently no formatter supports JSX files. If you're on a React project, copy the contents of the [`EsFormatter.sublime-settings`](https://github.com/LeanKit-Labs/touchstone/blob/master/formatting/EsFormatter.sublime-settings) (included in the main Touchstone repo) into a file named `.esformatter`, set `format_on_save` to `false` and place the file in the `components` directory (root, under which your components live).

###Linting Setup
* Next, go to Preferences -> Package Settings -> SublimeLinter -> Settings - User
* Look for the `lint_mode` option and be sure the value is set to `"load/save"`
* Look for the `show_errors_on_save` option and make sure it's set to `true`
* Look for the `show_marks_in_minimap` option and make sure it's set to `true`
* Save and close.

###Which `.jshintrc` Should I Use?!
If you're project involves web assets, you typically want the `webclient/.jshintrc` at the project root. Put the `specs/.jshintrc` file under your spec/tests folder. For directories containing Node.js code, use the `node/.jshintrc` file.
