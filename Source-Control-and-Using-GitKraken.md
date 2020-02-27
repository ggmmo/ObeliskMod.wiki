So you've got a Github account, you downloaded GitKraken, but you're still not sure how it all works. Think of Github like a Google Drive, or a Dropbox, except multiple people can edit files at any given time.

For this reason, branch protection has been enabled for this repository, to prevent errors from happening if two people upload changes to the same file at the same time.

## Getting Started

After installing GitKraken and going through the setup, you will want to clone the repository. There are a few ways to do this, one being through the URL. From the repository page on Github.com, click the green "Clone or Download" button, and then the little copy symbol beside the URL.

![Cloning Step 1]("https://github.com/ggmmo/ObeliskMod/blob/master/Using%20Git/Clone_1.PNG")

Now go into GitKraken and click "Clone a repo", if it isn't already selected

![Cloning Step 2]("https://github.com/ggmmo/ObeliskMod/blob/master/Using%20Git/Clone_2.1.PNG")

Then paste the URL into the box, and select a **directory** for the repository to be cloned into

![Cloning Step 3]("https://github.com/ggmmo/ObeliskMod/blob/master/Using%20Git/Clone_2.2.PNG")

After a short while, a notification should appear, saying that it has been cloned successfully, and give you the option to open the repository. Click this button, and you should be met with the following interface:

![Interface]("https://github.com/ggmmo/ObeliskMod/blob/master/Using%20Git/GitKrakenInterface.PNG")

The first step that you will want to do is to create a new branch. On the left pane are two panels: Local and Remote. Local, is everything that is on your computer. Remote, is everything that is on the primary database (github.com). In the centre of the screen, is a list of all of the "commits" that people have submitted to the repository.

There are 3 main terms that are used. 

- "Commit" is basically "file->saving" the current state of the directory folder and all of the files inside it. It's like saying "I'm happy with how everything is, or this is a point in time I want to save just in case things break in the future." When you create a commit, try to keep the message concise and descriptive. If you wish to add more, there is an additional space to write a more extended description below the summary.

- "Push" is when you upload, or push the local files onto the remote database

- "Pull" is when you download, or pull the remote database files into the local repository

In the "Local" section you should see a label named "master", which would have a green check mark next to it, meaning that it is "checked out", that this is the branch of files that you are looking at. This is the master branch, which is the core of everything that works, and is complete.
You will need to make your own branch in order to push to the repository, as pushing to the master branch is restricted, to prevent any commits that may break any code, or any conflicts that may occur.
To do this, simply right-click "master" under the local tab, then select "create branch here" and name the branch appropriately.

Now you should be good to go. As you make changes, GitKraken will show a "WIP" message at the top of the commit section. You can type in the box there, or in the box at the bottom right of the screen (if you don't see it, select the WIP commit). Before you commit, be sure to check the "Unstaged Files" section at the top of the right-hand side panel, and "Stage" all of the files that you wish to be a part of the commit (usually it will be all of the files in this section). After this, click "Commit".

![Commit File Changes]("https://github.com/ggmmo/ObeliskMod/blob/master/Using%20Git/CommitFiles.PNG")

Next click "push" and wait for the operation to complete. You should get a message appear saying "Pushed successfully to origin/<yourbranchname>".

Finally, right click the commit that you just made, and select "Start a pull request to Origin from Origin/<yourbranchname>" and you should be met with a panel that shows up on the left hand side. Fill out the appropriate sections, then scroll down and click "Create Pull Request". **Make sure you leave reviewers BLANK**

![Start Pull Request]("https://github.com/ggmmo/ObeliskMod/blob/master/Using%20Git/CreatePullRequest.PNG")

## Workflow

You should **always** perform the following steps in the following order:
Before starting, "pull" all of the current (if any) changes. After you are finished, "commit" all of your changes, with an appropriate summary message. "Push" all of your commits to the remote branch. Create a pull request for merging your branch into master.