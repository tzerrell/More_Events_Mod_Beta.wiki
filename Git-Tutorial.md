This is a tutorial for using git to contribute to the More Events Mod. If you prefer to use the command line, want a more streamlined workflow, or are interested in a significantly larger repertoire of features than is available through GitHub Desktop, then directly using git is for you.

##GitHub Account
If you do not already have a GitHub account, create one at https://github.com/join. Once you have an account, you should create a *fork* of the main project by going to https://github.com/VonMourn/More_Events_Mod_Beta while logged in and clicking the "Fork" button at the top right.

##Installation
If you previously used GitHub Desktop, then git is already installed. Otherwise, download and install git. If you need them, instructions are available [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

##Command Line
You will need to use git on the command line. On a Windows computer, this means you need to add the path of the git binary file (for me this is C:\Program Files (x86)\Git\bin) to the environment variable named PATH. I believe (but am not 100% certain) that git will be immediately available from the command line on a Linux or Mac system. From here on, when I tell you to enter a command, I mean into the command line.

##First Time Setup
There are three things you definitely want to set up when using git. The first two are your name and your email address, which will appear on GitHub as you enter them here:
    git config --global user.name "Your Name"
    git config --global user.email email@address.com
You also should specify a default text editor, as failing to do so can sometimes cause weird crashes. If you have nothing else, use notepad, but if you have a more advanced text editor go with that instead. The example below uses the path for

##Connecting a Remote Repository
(You can skip this step if you've already set up GitHub Desktop.)

Navigate in the command line to the folder you want to install the More_Events_Mod project files in (I recommend .../Paradox Interactive/Stellaris/mod for ease of in-game testing). If you already have a More_Events_Mod folder in this location, you will need to move it somewhere else (unless it already exists because you created it in GitHub Desktop or with a "git clone" command or equivalent -- in which case you can skip this whole step). Now enter "git clone https://github.com/Your-GitHub-Username/More_Events_Mod_Beta/" replacing Your-GitHub-Username with whatever your GitHub username is.