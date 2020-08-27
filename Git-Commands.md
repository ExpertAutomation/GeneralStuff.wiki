Welcome to the Git commands reference. 

* git clone <url> - Download from existing repo
* git show <commit> <file> - show file changes for commit
* git log - Show change history
* git diff commit 1 commit 2 - List changes between 2 commits
* git command --help - get git help
* git fetch - Get last changes from remote
* git pull - Update local repo to newest commit
* git pull origin <branch name> - pull changes from remote repo
* git stash - Stash changes
* git stash clear - Remove all stashed entries
* git merge <branch name> - Merge branch in to active branch
* git checkout <branch name> - Switch to branch
* git checkout -b <branch name> - Create a new branch and switch
* git checkout -b <branch name> origin/<branch name> - clone remote branch and switch
* git checkout -       -switch to last branch checked out
* git branch   - list branches
* git branch -av list all branches local and remote
* git branch -d <branch name> Delete branch
* git push origin -delete <branch name> Delete a remote branch
* git clone <file name> clone a file
* git push -u origin master  Push from remote repo
* git commit -m "message"  Commit changes
* git tag <tag name> Tag the current commit
* git rm -f <file name>  Remove a file
* git init Initialize your git repo
* git status  know the status
* git add <file name> add a file
* git add <file name> <file name>   Add multiple files
* git add -all  Add all updated files







Tell Git who you are	Configure the author name and email address to be used with your commits.
Note that Git strips some characters (for example trailing periods) from user.name.

                   1. git config --global user.name "Sam Smith"
                   2. git config --global user.email sam@example.com

Create a new local repository	 	
                   1. git init

Check out a repository	
 Create a working copy of a local repository:	
                   1. git clone /path/to/repository
 For a remote server, use:	
                   1. git clone username@host:/path/to/repository

Add files	
       Add one or more files to staging (index):	
                   * git add <filename>
                   * git add *

Commit	
       Commit changes to head (but not yet to the remote repository):	
                  * git commit -m "Commit message"

       Commit any files you've added with git add, and also commit any files you've changed since then:	
                  * git commit -a

Push	
       Send changes to the master branch of your remote repository:	
                  * git push origin master

Status	
       List the files you've changed and those you still need to add or commit:	
                  * git status

Connect to a remote repository	
       If you haven't connected your local repository to a remote server, 
       add the server to be able to push to it:	
                  * git remote add origin <server>

List all currently configured remote repositories:	
                  * git remote -v

Branches	
      Create a new branch and switch to it:	
                  * git checkout -b <branchname>

      Switch from one branch to another:	
                  * git checkout <branchname>

      List all the branches in your repo, and also tell you what branch you're currently in:	
                  * git branch

      Delete the feature branch:	
                  * git branch -d <branchname>

      Push the branch to your remote repository, so others can use it:	
                  * git push origin <branchname>

      Push all branches to your remote repository:	
                  * git push --all origin

      Delete a branch on your remote repository:	
                  * git push origin :<branchname>

Update from the remote repository	
          Fetch and merge changes on the remote server to your working directory:	
                  * git pull

To merge a different branch into your active branch:	
                  * git merge <branchname>

View all the merge conflicts:
                  *  git diff* 
View the conflicts against the base file:
                  *  git diff --base <filename>

Preview changes, before merging:
                 * git diff <sourcebranch> <targetbranch>

After you have manually resolved any conflicts, you mark the changed file:	
                 * git add <filename>

Tags	
You can use tagging to mark a significant changeset, such as a release:	
                 * git tag 1.0.0 <commitID>
                   CommitId is the leading characters of the changeset ID, up to 10, but must be unique. Get the ID using:	
                 * git log

Push all tags to remote repository:	
                 * git push --tags origin

Undo local changes	
If you mess up, you can replace the changes in your working tree with the last content in head:
Changes already added to the index, as well as new files, will be kept.
                 * git checkout -- <filename>

Instead, to drop all your local changes and commits, fetch the latest history from the server and point your local master branch at it, do this:	
                 * git fetch origin
                 * git reset --hard origin/master

Search	
Search the working directory for foo():	
                 * git grep "foo()"

