# git commands
git help - get help on git commands
git config - set config values
git config --global user.name- set global user.name
git config --global user.email - set global email
git config --global color.ui- enable color highlight
mkdir store - create a new directory
cd - enter directory
git init - initialize git repo 
git status - check repo status
git commit -m - commit staged changes with a descriptive message 
git log - view commit history with details like author,date, message
git add - add specific files to staging area (must specify file name)
git add --all - stage all files (tracked and untracked) in the current directory
git add *.txt - stage all .txt files in the current directory
git add docs/ - stage all files inside the 'docs' directory
git diff - show file changes not yet staged for commit 
git reset head license - unstage the license file that was previously added
git checkout -license - discard local changes to 'license' file 
git commit -a -m - '' - automatically stage tracked files an commit with a message 
git reset -soft head^ - undo last commit,keep changes in staging area 
git reset hard head^ - undo the commit and remove the file from the staging area 
git remote add origin - these commands make a bookmark which signifies that this particular rewmote refers to a URL
git remote add <address> - to add new remotes to our local repository for a particular git address
git remove rm - to remove a remote from local repository 
git push -u origin master - to push all the contents of our local repository that belongs to the master branch to the server
git clone - to clone or make a local copy of the global repository in your system
git branch testing - to create a new branch named testing
git branch to see all the branch present
git checkout testing - to switch to branch testing from the master branch 
ls - to see directories and files in the current directory
ls -la  - to see hidden directories and files within the current directory
git branch -d testing - to delete the testing branch