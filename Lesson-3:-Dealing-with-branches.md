1. Create a new branch in the local repository: ```git branch new-branch```
2. Switch from the main branch to the new branch: ```git checkout new-branch```
3. Edit the README.md file to add "Hej varlden."
4. Add the edited README.md file to the staging area: ``` git add README.md```
5. Commit the README.md file to the new branch: ```git commit -m "Edit README.md"```
6. Switch back to the main branch: ```git checkout main```
7. Merge the changes you made in the new branch to the main branch: ```git merge new-branch```
8. Check to see that the changes were incorporated in the main branch: ```cat README.md```
9. Delete the new branch: ```git branch -d new-branch```