
#Installation notes for Linux

### Git
The following instructions is for Debian based distributions such as; Ubuntu, Linux mint, Debian.

#### Installation
Open a terminal and type: 

  __`sudo apt-get install git`__

This can also be a good opportunity to install a graphical git tool sush as gitg.

### Git Flow
TBD

### Github
  * Follow sign-up procedure on Github
  * Generate and upload keys as described in [Github guide](https://help.github.com/articles/generating-an-ssh-key/)

### Githug
Open a terminal and type:

1. __`sudo apt-get install ruby`__
* __`sudo gem install githug`__

#### Starting the Game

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

