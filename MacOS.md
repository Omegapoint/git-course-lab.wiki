#Installation notes for Mac OS

###Git
There are several ways to install Git on a Mac. The easiest is probably to install the Xcode Command Line Tools. On Mavericks (10.9) or above you can do this simply by trying to run git from the Terminal the very first time. If you don’t have it installed already, it will prompt you to install it.


###Git Flow

Install and initialise git flow.
It can be done via command line (requires installing git flow) or through SourceTree (no extra installation)

```
brew install git-flow
git flow init
```

Check out course lab files

```
git clone git@github.com:Omegapoint/git-course-lab.git
```

###Github
* Follow sign-up procedure on Github
* Generate and upload keys as described in [Github guide](https://help.github.com/articles/generating-an-ssh-key/)

###Githug
* Verify that Ruby is installed (1.8.7 or higher)
* Run command `gem install githug`
* Test that installation succeeded by running `githug` command in the console.

###SourceTree
Sourcetree installation is pretty straightforward. Download a .dmg file and extract to Applications.