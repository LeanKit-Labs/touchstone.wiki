**Prerequisites**
* Install Visual Studio 2013.
* Install [ReSharper](http://www.jetbrains.com/resharper/).


> If you need a license key for Visual Studio and/or ReSharper (or if you need the .iso installer for Visual Studio), talk to our infrastructure group.

###Formatting Setup
* Install the [ReSharper.AutoFormatOnSave Visual Studio Extension](http://visualstudiogallery.msdn.microsoft.com/b5445a42-8c98-43cc-a4c5-7f7496f647c6)
* On your ReSharper menu in Visual Studio, select "Manage Options"
* On the "Import/Export Settings" menu (near top left), select Import From File.
* Assuming you've cloned the touchstone repo, browse to the [`formatting/JavaScript-ReSharper.DotSettings`](https://github.com/LeanKit-Labs/touchstone/blob/master/formatting/JavaScript-ReSharper.DotSettings) file and import it.
* Next, install the [EditorConfig Visual Studio Extension](http://visualstudiogallery.msdn.microsoft.com/c8bccfe2-650c-4b42-bc5c-845e21f96328)
* Then copy the [`.editorconfig`](https://github.com/LeanKit-Labs/touchstone/blob/master/.editorconfig) file from the touchstone repo to the root of where you store your git repositories. (EditorConfig will check each parent directory until it finds an `.editorconfig` file, so as long as it's above where your VS Projects are stored, you should be fine.)

###Linting Setup
* Install the [Web Essentials](http://vswebessentials.com/) Visual Studio Extension.
* In Visual Studio, after opening a project, open the Web Essentials Menu and select "Edit Global JSHint settings"
* Clear the contents of the jshint settings file.
* Copy and paste the contents of the [`linting/JavaScript/VisualStudio/.jshintrc`](https://github.com/LeanKit-Labs/touchstone/blob/master/linting/JavaScript/VisualStudio/.jshintrc) file into the Web Essentials jshint settings file. Save and close.
* JSHint errors will now appear in your Error List window in Visual Studio.

The Visual Studio `.jshintrc` file is intended to be used with the Web Essentials extension. In general, it should cover any client JavaScript linting concerns. However, the `specs/.jshintrc` file should be used if tests are introduced to the .NET-based JavaScript code.

###ProGet

ProGet is where we store private NuGet packages. It also serves as a local cache to the main NuGet repository feed. Set it up in Visual Studio by following [these directions](http://inedo.com/support/documentation/proget/feeds/nuget/visual-studio-extension). Our package URL is http://packages.leankitdev.com/nuget/nukit




