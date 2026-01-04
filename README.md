# **Git Commands to Remember**

**To initialize a Folder into a git repository**

git init

creates a hidden folder called .git which stores the data about our repo like commits, history, branches ..etc



**Creating a Readme markdown file (Optional)**

git add README.md

This creates a md file that GitHub reads and shows it in the UI basically this contains your instructions about the repo.



**Adding the code changes (Staging)**

git add <file name>

**For all files**

git add .

this stages all the files you mentioned there for the reviewing purpose before the actual commit



**Committing the changes**

git commit -m "first commit"

This stores the snapshot of your work in the branch that you are currently on



**Git naming convention changes**

git branch -M main

This renames the current branch name to main -M is for force rename, Usually you'd be in the master branch which the name is discouraged 



**Referencing the local repo with the remote repo with ssh (works both for private and public repos)**

git remote add origin https://github.com/coderboy112/new-repo-instructions.git

This maps your current local repo with your remote repo so that the repo pushes to the remote correctly, here we usually use https method but for some reason i couldn't use it for the private repos



**Pushing the repo**

git push -u origin main

This pushes the local repo to the remote repo's main branch if you did not configure the branch security you could push any other branch code to the main which would do a damage to repo catastrophically so check in which repo you are on before pushing it





**Checking the Working Branch**

git branch

Lists all the local branches gives you a asterisk on the current working branch



**Creating a new branch and switching to it**

git checkout -b <branch name> 

Here branch name usually will be <working section>/<name>

ex: bugfix/password, feature/email, update/update-policy



After you are done with the commits and pushes to the branch you will need to raise a PR (PR: Pull Request (Basically telling that this task has been completed take my work and merge it in your codebase and update it with my work)) in the GitHub and the main person will review your changes and merge it in the main



After the merging done

delete your branch using



**Delete the Branch (local)**

git branch -d <branch name>



**Delete the Branch (Remote)**

git push origin --delete <branch name>



**Next steps**

git checkout main

git pull

These commands will update your current local repo with the changes that are there in the remote main branch



Then the next command should be 
creating a new branch and work on it (continues in a loop)

