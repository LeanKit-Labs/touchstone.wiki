## Windows

## Mac/Linux

> Do *NOT* use HomeBrew or any other package manager to install Node. If you have done so, you will need to remove it, and start with a clean slate

Currently, the way Node.js should be installed is via [nvm](https://github.com/creationix/nvm) (Node Version Manager).

* Following the instructions on that page to install nvm.
* Verify that your `.bashrc`, `.profile` or `.zshrc` was, in fact, updated with a line sourcing nvm. 
* If it wasn't, then add this to your `.bashrc`, `.profile` or `.zshrc` (whichever is relevant to your system):
```
source ~/.nvm/nvm.sh
nvm use default
```
* Next install any node versions which you will need. (`nvm ls-remote` will show you all the versions available. Typing `nvm` in your terminal will show you what commands are available).
* Pick your default version of node and alias it. For example, running `nvm alias default v0.10` in your terminal will ensure that the latest version of v0.10 on your machine will be the default Node.js version. (And since you added `nvm use default` in your dotfile, when you open a terminal, that version will be in place.)