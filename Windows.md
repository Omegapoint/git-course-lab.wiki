#Installation notes for Windows

### Git

#### Installation
1. Download git from: [git-for-windows.github.io](Git for Windows)
1. Run the installer and choose your preferred settings (i.e GIT Bash or CMD etc)

#### Set PATH environment variable
1. Go to "System" through search bar.
1. From there, select “Advanced system settings” → “Environment Variables”.
1. In case the PATH variable is already set edit and append the bin directory location of your git installation.

Else, create a new variable named PATH and set the bin directory location of your git installation as value.

###Git Flow
Gif Flow can be used in [SourceTree](https://www.sourcetreeapp.com/)
 with no additional configuration required.

To use Git Flow in GIT Bash or CMD additional installation instructions can be found at: [https://github.com/nvie/gitflow/wiki/Windows](https://github.com/nvie/gitflow/wiki/Windows) 

###Github
* Follow sign-up procedure on Github
* Generate and upload keys as described in [Github guide](https://help.github.com/articles/generating-an-ssh-key/)

###Githug
1    Githug requires ruby which can be downloaded here: [Rubyinstaller](http://rubyinstaller.org/)
2    When installation is completed githug can be installed from PowerShell or CMD by the following command:
    gem install githug

####Starting the Game

After the gem is installed change directory to the location where you want the game-related assets to be stored.
Then run `githug`:

    githug

You will be prompted to create a directory.

    No githug directory found, do you wish to create one? [yn]

Type `y` (yes) to continue, `n` (no) to cancel and quit Githug.

####Commands

Githug has 4 game commands:

 * play - The default command, checks your solution for the current level
 * hint - Gives you a hint (if available) for the current level
 * reset - Reset the current level or reset the level to a given name or path
 * levels - List all the levels

### SourceTree
Sourcetree can be downloaded here: [SourceTree](https://www.sourcetreeapp.com/)
