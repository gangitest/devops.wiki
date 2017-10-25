Welcome to the devops wiki!
Git Source Control

Git is a distributed source/version control system (DVCS). Distributed means there is no central repository server so there is no client/server in this model. Instead of a single server housing the central repository, everyone has a complete copy of the repository. Developers clone repositories and have instant access to all branches and history from their local copies, or clones. Operations such as checkouts, viewing history, committing changes, etc. are much faster than client/server systems such as Subversion.

    Git is an open source distributed version control system
    Git is not a client/server based product. Everyone has a complete copy of the entire repository
    Git if free
    Git is widely used and many developers are already familiar with how to use it
    Git handles concurrent development so developers can make changes to the same code base and merge changes when conflicts arise
    Git has many GUIs and command line tools available to manage your code. Some you can purchase and others are free

Git requires 3-steps to complete many operations. Unlike Subversion, where you add a new file and then commit this added file back to the central repository on the server to share with everyone else, a Git add and commit only changes your local workspace and repository. The 3rd and final step of a Git operation would be a push, which would deliver all your local workspace/repository changes to the “origin” repository from which you created your copy/clone. Then anyone cloning that repository, or updating (pull) their existing clone, would receive your latest pushed changes.

With Git, whenever you add a new file, or change an existing one, the first thing you would do is “git add” that file. This puts your change into a “staging” area within your workspace/clone. To checkin your changes to your clone, you would “git commit” your changes. At this point, you have committed all your code changes to your local clone, however, you have not shared this with your master repository. To do this, your last step would be a “git push” operation. At this point, when other developers accessing this same master repository issue a “git pull” command, they will pull in all changes that were pushed by other developers. Git is a very powerful distributed source control system and is one of the best ones I know of.

A Git repository is usually accessed via it’s URL. For example if the Git “master” is hosted by a system named “our.gitserver.com” and your repository is called “MyRepo”, then your Git URL might look something like this:

    http://our.gitserver.com/MyRepo

Git servers can also be access via SSH (Secure Shell) and this would require setting up SSH keys and using another formatted URL for SSH access. We will describe this later in our Advanced section, so for now, we will use the HTTP access method.

We will use this URL thru the rest of the examples below. Git also uses some standard branch structures like Subversion, but the are stored differently. The main branch that every default Git repository has is:

    master

The “master” branch is equivalent to trunk or mainline in other Source Control systems. Typically all other branches in Git are accessed the same way as master. Tags are different and will be discussed in the Advanced section.

Command Line Basic Operations

    Create a new workspace (git clone) from the master (mainline) and populate a local “MyWork” directory:

    git clone http://our.gitserver.com/MyRepo MyWork

2. With Git, you need to “checkout” the branch you want to work on in your workspace. To start working on the “master” branch:

    git checkout master

3. To display your local branches:

    git branch

4. To display your local branches and all branches in the origin:

    git branch -a

NOTE: With “git branch” commands, you will see an asterisk (*) next to the branch that’s active in your workspace. This is the branch your workspace is currently set to. Any changes made in this workspace, added, deleted, committed etc, are performed in this branch.

5. Diff the local copy of “file.txt” with your local Git clone repository version:

    git diff file.txt

6. View the history of a file changes for “file.txt”:

    git log file.txt

7. Schedule a new file “newfile.c” to be added to the repository:

    git add newfile.c

8. Schedule a file “file.c” for deletion from the repository:

    git rm file.c

9. Rename the file “file.c” to “newfile.c” in your workspace:

    git mv file.c newfile.c

NOTE: Remember for add, rm and mv Git operations, these actions are performed on local files and directories in your current workspace. To make these changes in the master (origin) repository, you must “git commit” these change back to your local repository. A “git push” would push all your local repository commits back to the origin repository to share with others.

10. Commit all changes made in the current workspace, back to the origin repository:

    git commit -m “My latest changes to fix everything”

11. Commit one locally changed file “file.c” from your workspace back to the server repository:

    git commit -m “Fixing my broken code” file.c

12. Push all your local workspace/repository committed code changes back to the origin repository:

    git push

13. Update your local workspace with the latest changes from the origin repository:

    git pull

