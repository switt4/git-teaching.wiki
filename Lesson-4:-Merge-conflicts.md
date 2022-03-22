1. Create new branch: ```git branch newer-branch```
2. Switch to new branch: ```git checkout newer-branch```
3. Edit README.md: ```echo "Hola mundo." > README.md```
4. Add edited README.md to new branch staging area: ```git add README.md```
5. Commit edited README.md to new branch: ```git commit -m "Edit README.md"```
6. Check the contents of the README.md file: ```cat README.md```
7. Switch back to the main branch: ```git checkout main```
8. Edit README.md: ```echo "Hallo Welt." > README.md```
9. Add edited README.md to main branch staging area: ```git add README.md```
10. Commit edited README.md to main branch: ```git commit -m "Edit README.md"```
11. Check contents of README.md file: ```cat README.md```
12. Merge new branch into main branch: ```git merge newer-branch```
- Git should give a merge conflict error, as the same line in the README.md file is different in the new branch versus the main branch.
13. Open the README.md file and manually fix the merge conflict to that the README.md file contains "Hola mundo."
14. Add edited README.md file to staging area of main branch: ```git add README.md```
15. Commit edited README.md file to main branch: ```git commit -m "Fix merge conflict with README.md"```
16. Check the contents of the README.md file: ```cat README.md```
17. Delete the new branch: ```git branch -d newer-branch```