# Welcome to the git-teaching wiki!

The following steps can be run either using the binder link on the README or locally if you have a working installation of Git.

## Lesson 1: Creating a local git repository and making your first commit
1. Create a new directory: ```mkdir my-first-repository```
2. Change directories to your newly created directory: ```cd my-first-repository```
3. Convert your new directory into a local git repository: ```git init```
4. Add a new markdown Readme file: ```touch README.md```
5. Check the status of your local git repository: ```git status```
- You should see that git has found the new ```README.md``` file but is currently not tracking it.  This means that the ```README.md``` file is still in your working area.
6. Add the ```README.md``` to the git staging area: ```git add README.md```
7. Check the status again: ```git status```
- You should now see that the ```README.md``` file is in the git staging area ready to commit to the local repository.
8. Commit the ```README.md``` file to the local git repository with a commit message: ```git commit -m "Add README.md"```
9. Check the status again: ```git status```
- You should see that the ```README.md``` has been moved from the staging area to the local repository and you have no untracked files and nothing in the staging area.
10. Check out the history of the repository: ```git log```
- You should see a list of commits documenting the history of the repository.

