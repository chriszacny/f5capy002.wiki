## Python Install - Linux / macOS Instructions
* Most Linux / macOS installations are shipped with Python installed by default. To verify:
* Open up Terminal.app
* Run python
* You should be presented with some Python version information and an interpreter prompt, denoted by:
    
        >>>

* Once you've confirmed your install, type exit() or simply close Terminal.app 
* If you don't have Python installed:
    * macOS: Download and run through the dmg installer here: https://www.python.org/downloads/release/python-2714/. You can also try Homebrew if you'd rather.
    * Linux: You'll need to use your package manager to install, or compile from source (download the gzipped source tarball). 
* If something goes awry, send me a message and we can work through it.

## Python Install - Windows Instructions
* [Windows MSI Installer](https://www.python.org/ftp/python/2.7.14/python-2.7.14.amd64.msi) - Python 2.7
    * I haven't run through the Windows installer in awhile, but I believe it is something like:
        * On the welcome screen, check the box to 'Add Python 2.7 to the PATH' 
        * Click 'Customize Installation' (the second select item)
        * Include all optional features
        * On 'Advanced Options' make sure to select 'Install for All Users'
        * Leave everything else as default.
    * Test your new install by running cmd.exe. Then at the command prompt, type python. Verify you get something like:

            >>>

    * Type exit() and then ENTER to exit.

## Google Exercises
* Download these: https://developers.google.com/edu/python/google-python-exercises.zip