This is a tutorial for using git to contribute to the More Events Mod. If you prefer to use the command line, want a more streamlined workflow, or are interested in a significantly larger repertoire of features than is available through GitHub Desktop, then directly using git is for you.

This is a rather minimal introduction, intended to get you the basics to use git for our project as quickly as possible. It does not give you enough background to deal with the problems that will inevitably crop up. When they do come up, feel free to ask me questions. If you want a tutorial that will actually teach you git (rather than just the commands for doing the basic things we use on our project), I recommend reading [chapter 2 of this online book](https://git-scm.com/book/en/v2/). While this tutorial is intended to get you started quickly, it will not give you a good foundation for using git in the long term. If you do not expect to eventually read at least chapter 2 of [this book](https://git-scm.com/book/en/v2/), you are probably better served [[using GitHub Desktop|GitHub-Desktop-Tutorial]] instead.

##GitHub Account
If you do not already have a GitHub account, create one at https://github.com/join. Once you have an account, you should create a *fork* of the main project by going to https://github.com/VonMourn/More_Events_Mod_Beta while logged in and clicking the "Fork" button at the top right.

##Installation
If you previously used GitHub Desktop, then git is already installed. Otherwise, download and install git. If you need them, instructions are available [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

To avoid odd crashes, you will need to specify a text editor, and notepad doesn't really work for this purpose. If you don't have a preferred advanced text editor, I recommend installing [Notepad++](https://notepad-plus-plus.org/).

##Command Line
You will need to use git on the command line. On a Windows computer, this means you need to add the path of the git binary file (for me this is C:\Program Files (x86)\Git\bin) to the environment variable named PATH. I believe (but am not 100% certain) that git will be immediately available from the command line on a Linux or Mac system. From here on, when I tell you to enter a command, I mean into the command line.

##First Time Setup
There are three things you definitely want to set up when using git. The first two are your name and your email address, which will appear on GitHub as you enter them here:

    git config --global user.name "Your Name"
    git config --global user.email email@address.com

You also should specify a default text editor, as failing to do so can sometimes cause weird crashes. If you have nothing else, use notepad, but if you have a more advanced text editor like notepad++ go with that instead. The example below is the path I use on my computer.

    git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -nosession"

The extra flags after the path are important. You likely need to adjust them or remove them if you use a different editor.

##Connecting a Remote Repository
(You can skip this step if you've already set up GitHub Desktop.)

Navigate in the command line to the folder you want to install the More_Events_Mod project files in (I recommend .../Paradox Interactive/Stellaris/mod for ease of in-game testing). If you already have a More_Events_Mod folder in this location, you will need to move it somewhere else (unless it already exists because you created it in GitHub Desktop or with a "git clone" command or equivalent -- in which case you can skip this whole step). Now enter "git clone https://github.com/Your-GitHub-Username/More_Events_Mod_Beta/" replacing Your-GitHub-Username with whatever your GitHub username is.

Now you should be properly set up. To confirm this, type

    git status

The output should read

    On branch master
    nothing to commit, working directory clean

(The branch might have a different name.)

##Setting upstream
To make it easier to submit work to our project, I recommend entering

    git remote add upstream https://github.com/VonMourn/More_Events_Mod_Beta.git

which will give the name "upstream" to the main project repository on GitHub.

##Committing Your Work (saving it in git)
When you are ready to save changes you have made in git, type

    git commit -a -m "[description]"

where [description] is a short (one line) summary of what you have changed. This summary is mandatory.

You can confirm that this worked correctly by typing "git status", which should say that there is "nothing to commit, working directory clean". You can also use "git status" to see if you have committed all your current work to git -- if so, you'll get the same message, if not, you'll get a list of files that differ from the current git commit.

##Branches
If you want to make a new branch for your project, type

    git checkout -b [branchname]

where [branchname] is what you want the branch to be called (no spaces).

If you want to switch branches, type

    git checkout [branchname]

where [branchname] is the existing branch you want to switch to.

Note that you cannot switch branches if you have made changes that you have not yet committed to git.

##Pushing Your Work (publishing it to your GitHub fork)
If you want to publish your work to your GitHub fork so that other members of the project can see it, you will need to use the "push" command. To do this, type

    git push origin [branchname]

where [branchname] is the name of the branch you want to publish.

##Submitting Pull Requests (submitting your work to the mod)
When you are ready to have the work included in the mod, you will submit a pull request. This is done on the GitHub website, rather than through git. Before you can submit a pull request, you first have to push the branch you want included in the mod to your GitHub fork. Then, navigate to that branch on your GitHub account. Near the top left, you should see a "New pull request" button. Click this. 

Verify that the "base fork" is VonMourn's version of the repository, the "base" (branch) is "master", the "head fork" is your version of the repository, and the "compare" (branch) is the branch you want to submit. Click "Add pull request", add a title and description so our admins know what you're submitting and click submit.

Know that until our admins accept your request, any changes you push to this branch of your repository on GitHub will also be added to your pull request. This is useful if you have last minute corrections or additions, but if you want to work on something else, you *need* to do so in a different branch (at least until your pull request has been accepted).

##Pulling (getting newer versions of the project)
If you want to get a more recent version of our project (i.e., if someone else has made changes and you want them on your computer), you will need to pull from GitHub. To do this, first commit your current work, then type

    git pull upstream master

This will download the latest version of our mod and *merge* it with your current work. You should not pull if you have uncommitted changes.

##Merging (combining branches)
When discussing pulling, I mentioned that it merges the update with your current work. This merging is a primary feature of git. It will attempt to intelligently combine the files from the update with the files you have worked on to produce files containing both sets of features. Usually it's quite good at this, but sometimes it fails, in which case you get merge *conflicts*. These have to be resolved by manually editing the files with conflicts to combine the two versions. To see which files have conflicts, type "git status".

##More Information
This is a quick summary of how to use git for our project. I have not included many nuances or potential problems with these commands. For a better and more comprehensive book on learning git, go to https://git-scm.com/book/en/v2/