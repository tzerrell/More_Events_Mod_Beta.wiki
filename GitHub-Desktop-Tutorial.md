If you have not used git or GitHub before, and are not planning on using particularly advanced features of git/GitHub, then GitHub Desktop is a good tool for publishing your additions to our project. It is available for both Windows and Mac; I'm on Windows so that is the version I'll describe, but I believe they are very similar.

##GitHub Account
I recommend setting up a GitHub account prior to installing GitHub Desktop. If you do not already have one, you can create your account [here](https://github.com/join). Once you have an account, you should create a *fork* of the main project by going to https://github.com/VonMourn/More_Events_Mod_Beta while logged in and clicking the "Fork" button at the top right.

##Installation
First [download GitHub Desktop](https://desktop.github.com/). Run the installation file you downloaded; it will walk you through the installation process, and will automatically start the program at the end of installation.

##Setup
The first time the program runs, it will ask you to set up some basic information. Fill this out. You should know that the name and email address you provide will be made available to anyone who looks at your contributions to any GitHub project.

##First Use
After you've filled out the setup information, the program will automatically start a tutorial. Going through this tutorial will show you how to do the basic tasks of git: creating a new *branch* that you will make your changes to, *committing* your changes to this branch, and submitting a *pull request* to have your changes added to the project.

The "Tutorial" repository created by doing this tutorial is private, so if you ever want to experiment with how GitHub Desktop works without changing project files, this is a good place to do it.

##Adding the More Events Mod repository
Once you are done with the tutorial, you will want to add our project's *repository* in GitHub Desktop. Click the + symbol at the top left. This brings up a menu with three tabs on the top. Click the tab labeled "Clone". You should see "More Events Mod Beta" appear in the list (if it doesn't, you may not have forked the project; you can do this online). Click this menu item, then at the bottom click the check mark which says "Clone More Events Mod Beta".

This will bring up a menu which asks you to choose a file location. I strongly recommend installing in .../Paradox Interactive/Stellaris/mod, as this will mean you can test your files without having to copy them anywhere. *WARNING:* If you already have a More_Events_Mod folder in this location, you will need to move it somewhere else before doing this step. This will copy the files from the GitHub project to this location. If you have made changes to the mod that are not yet reflected in the project (technically: on your fork of the project), then you will have to copy those changes from wherever you moved those files to back into the cloned repository you just made.