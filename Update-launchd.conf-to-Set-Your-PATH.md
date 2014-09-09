In Mac OS X, GUI programs that use a shell do *not* get a shell that processes your user or env dotfile. As a result, programs like ST3 will not have a `PATH` set. To get around this, we recommend doing the following:

* In your terminal, run `echo $PATH`. You will likely see something akin to "/Users/Jim/.nvm/v0.10.30/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin"
* Copy the echoed `PATH` (highlight it and press Command+C)
* Next, in the terminal, run `sudo nano /etc/launchd.conf`. This will open Nano, a simple terminal-based editor.
* Append to the file: "setenv PATH " followed by the path value in your paste queue. In my case, it looks like this: 

> `setenv PATH /Users/Jim/.nvm/v0.10.30/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin`

* Control + O, then Enter to write the file
* Control + X to exit Nano

> NOTE: There are some drawbacks to the above approach. If your path changes, you'll need to update this file to reflect the new path.