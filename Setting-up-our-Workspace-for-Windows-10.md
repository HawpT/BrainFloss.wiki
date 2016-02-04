## Prerequisites

Download and install python 2.7, and remember the directory you installed it to. you will need it in a second.
[Download Git](https://git-scm.com/downloads). Make sure to use the **windows style to unix style** option as well as **git for cmd**

## Enable Git, Python, and Pip in CMD.exe
Open the windows **Advanced System Settings** and open the **Environment Variables** dialogue.

In the bottom box, **System Variables**, highlight the **Path** variable, and hit edit. At the bottom of the picture below, you can see I have added the directory to which I installed my python as well as the subfolder scripts. This will enable you to execute python.exe and pip.exe from any directory when you are working in cmd. You don't need to type the .exe either. Now test this out. Type **pip** into cmd. Also, try typing **python**. You should see multiple lines of responses from running those programs. Make sure you re-start cmd before you try this.
![](http://i.imgur.com/0TH7wad.png)

## Set Up Workspace
We are now going to install **virtualenv** by using pip!
I installed virtualenv in my python directory as well. Wherever you want to put it, type **pip install virtualenv**

Now navigate to where you want to put your workspace.
I put mine here: **C:\users\kevin\**. Now type **virtualenv brainfloss-workspace** or whatever other name you choose. This will create a new folder that is essentially a sandbox in which we can install things and run them, isolated from the rest of our system.

Navigate inside of this new folder. We are now going to grab some useful files from our partner's git.
Initialize and download their files. 

**git init**

**git remote add origin https://github.com/TheBigTeam/hamath-workspace**

**git pull origin master**

Now to make sure we are all using the same version of software, we just downloaded a requirements.txt among other things. We are going to pip the contents of that file. 
**pip install -r requirements.txt**

Now we should have installed Django 1.9.2 in the sandbox, as well as updated our pip to 8.0.2 in case it wasn't already current.

Now if you type dir into cmd, you should see something like this
![](http://i.imgur.com/UP2tdjL.png)


