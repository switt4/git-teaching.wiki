1. Navigate to GitHub.com, log in, and create a new repository.
- Add a README.md
- Set license to GPL-3.0 License
2. Copy the URL of the repository (e.g., ```https://github.com/gitUser/my-repository```) 
3. Back in the binder (or local machine terminal), clone your new repository: ``` git clone <url>```
4. Create a new branch: ```git branch new-branch```
5. Switch to new branch: ``` git checkout new-branch```
6. Edit the README.md
7. Add the README.md file to the new branch staging area: ```git add README.md```
8. Commit the README.md to the new branch: ```git commit -m "Edit README.md"```
9. Push your changes back to your remote repository: ```git push```
- Git should give an error message about your remote repository not having a branch called ```new-branch```.
- Follow the recommendations to use the ```--set-upstream origin``` option to ```git push```.
10. Retry pushing the changes using the correct git command: ```git push --set-upstream origin new-branch```
11. Back on GitHub, check your repository to see if the new branch and edited README.md are now also on the remote repository.
12. Using the GitHub web interface, create a pull request for your ```new-branch```.
13. Follow the prompts on GitHub to compare the changes between the main branch and the new branch, merge the pull request, and delete the new branch.
14. Back in the binder terminal interface, update your local copy of the remote repository with the updated remote repository: ```git pull``` 