Welcome to the EvolvingRepo wiki!

In order for our teams to make use of Git in the best way, we need to adopt a few "best practices." These practices will:

## Make our development process more organized
Make it easier to perform a rollback because our development will be documented in the best way
Allow a new developer to quickly learn how an application works
 This is an evolving document so if you want to make any changes, then we can discuss.
## A commit should contain related code changes
Think of a commit as a wrapper for a bunch of code changes. Everything in that wrapper should be related in some way. If you're working on a bug fix and find another bug along the way, separate those two changes into different commits. This will make it easier for others to look through the history of commits and quickly find what kind of code change were made when.
## Make useful commit messages
A commit message should describe what code changes were made in that commit. At the end of the message, include the ticket number for reference. This will:
Make it faster to find a change without having to read the actual code changes too in depth
Communicate to others why you made the change you made
Make it easier in the long run when having to rollback code
## Commit squash
Squashing is combining multiple commits together into one cleaner commit with a new commit message. This allows us to clean up the git history by getting rid of tiny or un-meaningful commits. Always squash empty commits
git rebase -i HEAD~<number of commits>
e.g. git rebase -i HEAD~3 squashes the last 3 commits into 1
This command takes all commits from the most recent one to the number you specify and squashes them.
This will open your text editor so you can select which commits to squash. Change the word “pick” to “squash” to squash that commit. After you are done deciding which ones to squash, the next screen will allow you to type in a new commit message. Erase all the previous commits from the editor and type a new commit message that relates to the combined commit.
## Rebase your branch before opening a pull request
git rebase <remote-branch>
If you’re the only one using the feature branch, then do this push:
git push -f origin <branch-name>
Rebasing is the process by which you take commits from a remote branch (branch on an online github repository) and incorporate them into your local branch on your computer. You will not be able to push your local commits to a remote repository before you incorporate what others have pushed online into your branch. You will typically be rebasing against the master/dev/qa branches. This will create a clean linear history of commits.

## Don't push to an upstream master!
An upstream master is the branch on the remote github repository that holds the latest bug-free code that has been tested vigorously. This upstream branch is never modified by anyone directly because code that goes in this branch needs to be tested. Changes to this branch are done from the QA branch.


PUSH = FETCH + MERGE


git remote -v

Shows the Log -> 
git log

Updates my local Clone with Upstream -> 
git pull upstream master

Update my Github Fork Repo with Local -> 
git push origin master

git commit -am 'message'


Making your own Alias ->
git config --global alias .st status
git config --global alias .rm remote


Renaming a Branch ->
git branch -m new_branch_name

Making a branck ->
git branch <branchName>

See your current branch ->
git branch

Switching to different branch ->
git checkout <branchName>

Pushing it to your Fork ->
git push origin <branchName>

Getting your changes from branch ->
git pull origin <branchName>

Deleting a branch ->
git branch -d branchName

REBASE/ reset
**************
git reset --soft HEAD~2
git commit -m ""
git push origin +master 


to check the difference in staged file
***************************************
git diff --cached


"undo" the git add that was done for that file
***********************************************
git reset HEAD <file>

GIT cool features:
*******************
Githook  & commitizen 