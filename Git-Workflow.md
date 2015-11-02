![Git Workflow](http://i.imgur.com/S5RMNkM.png)

This is the basic workflow we will have for adding a new feature to the project. It is very important to avoid conflicts because they are almost always a huge headache that usually result in deleting the project version you are at right now and redownloading, then copy pasting the code back in.... which sucks.

Edit: I realize the picture probably isn't that clear. A conflict is when there is code on the working branch (e.g. master) that is in place of code that you have. For example, Dev 1 writes "print(5);" in the main method and pushes it to "feature1". Dev 2 writes "print(10)" and pushed it to "feature2". Dev1 merges. Dev2 merges. Now there is a conflict because it is unclear which feature should take precedence, even if Dev1 merges first. For this reason, we will try to work on separate files when possible.

Anyways, the commands listed in the pictures should be done generally in that order. I'll give a basic overview for the most common commands, and you can look up other ones.

    git add --all = add any new files in the current directory to the git file

    git commit -m "message" = 'save' the state of the project to your local repo. Adding a good message of what   
    you've done is important. I usually try to get a full sentence description in

    git push origin master = 'push' your most recent commit ('master') to the remote repo on Github ('origin'). 
    Don't do this in our workflow. The master branch is only for completed features, we should only have 
    deployable code in there, and thus only update it by merging from a branch.

    git branch "feature1" = create a new branch called "feature1". This does not switch your current branch to 
    that branch

    git checkout "feature1" = switch the current branch to the "feature1" branch. Any commits you make will now 
    save to that branch only

    git merge "feature1" master = avoid doing this when possible. Submit a pull request through github, and 
    @jmankhan will make sure the merge goes through properly.
 
    git pull origin master - download the most recent code from the remote repo ('origin') to your local repo's 
    master branch. you can download code from any branch by replacing origin with the branch name (e.g.  
    "feature1") and you can add it to any of your local branches by replacing 'master' with a branch name

    git status - tells you what branch you are on, what files are in your repo (and which ones aren't), what your 
    commit version is, if you have the most recent master branch, and more.
