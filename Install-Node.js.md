## Windows

**Prerequisites**:
* [Install msysgit](http://msysgit.github.io/)
* [Install PowerShell](http://technet.microsoft.com/en-us/library/hh847837.aspx)
* Enable PowerShell scripts by entering `set-executionpolicy remotesigned` in a PowerShell prompt.

For Windows, we're currently using [nodist](https://github.com/marcelklehr/nodist) to manage different version of Node.js being installed side-by-side.

* Follow the DIY Install instructions in the [nodist README](https://github.com/marcelklehr/nodist). We recommend using GitBash to clone the nodist repo, and then do the other steps (SETX steps for environment variables and the nodist selfupdate) in Powershell.
* It's likely you will need to reboot once you set your env variables (the SETX steps).
* Be sure to set a default global version (for example, `nodist 0.10.31`).



## Mac/Linux

**Prerequisites**:
* If it's not already installed for some reason, [install Git](http://git-scm.com/download)

> Do *NOT* use HomeBrew or any other package manager to install Node. If you have done so, you will need to remove it, and start with a clean slate

For Mac OS X & Linux, we are using [nvm](https://github.com/creationix/nvm) (Node Version Manager).

* Following the instructions on that page to install nvm.
* Verify that your `.bashrc`, `.profile` or `.zshrc` was, in fact, updated with a line sourcing nvm. 
* If it wasn't, then add this to your `.bashrc`, `.profile` or `.zshrc` (whichever is relevant to your system):
```
source ~/.nvm/nvm.sh
nvm use default
```
* Next install any node versions which you will need. (`nvm ls-remote` will show you all the versions available. Typing `nvm` in your terminal will show you what commands are available).
* Pick your default version of node and alias it. For example, running `nvm alias default v0.10` in your terminal will ensure that the latest version of v0.10 on your machine will be the default Node.js version. (And since you added `nvm use default` in your dotfile, when you open a terminal, that version will be in place.)