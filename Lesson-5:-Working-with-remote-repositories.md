1. Navigate to GitHub.com, log in, and create a new repository.
- Add a README.md
- Set license to GPL-3.0 License
2. Copy the URL of the repository (e.g., ```https://github.com/gitUser/my-repository```) 
3. Back in the binder, make sure you are in the home directory: ```cd ~```
3. Clone your new repository: ``` git clone https://github.com/gitUser/my-repository```

```
jovyan@jupyter:~/my-first-repository$ git clone https://github.com/gitUser/my-repository
Cloning into 'my-repository'...
remote: Enumerating objects: 11, done.
remote: Counting objects: 100% (11/11), done.
remote: Compressing objects: 100% (7/7), done.
remote: Total 11 (delta 1), reused 4 (delta 1), pack-reused 0
Receiving objects: 100% (11/11), 13.96 KiB | 3.49 MiB/s, done.
Resolving deltas: 100% (1/1), done.
```

4. Create a new branch: ```git branch new-branch```
5. Switch to new branch: ``` git checkout new-branch```
6. Edit the README.md
7. Add the README.md file to the new branch staging area: ```git add README.md```
8. Commit the README.md to the new branch: ```git commit -m "Edit README.md"```

```
jovyan@jupyter:~/my-repository$ git branch new-branch
jovyan@jupyter:~/my-repository$ git checkout new-branch
Switched to branch 'new-branch'
jovyan@jupyter-:~/my-repository$ git add README.md
jovyan@jupyter-:~/my-repository$ git commit -m "Edit README.md"
[main 51629ab] Edit README.md
 1 file changed, 1 insertion(+), 1 deletion(-)
```

9. Push your changes back to your remote repository: ```git push```
- Git should give an error message about your remote repository not having a branch called ```new-branch```.
- Follow the recommendations to use the ```--set-upstream origin``` option to ```git push```.

```
jovyan@jupyter:~/my-repository$ git push
fatal: The current branch new-branch has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin new-branch
```

10. Retry pushing the changes using the correct git command: ```git push --set-upstream origin new-branch```

```
jovyan@jupyter:~/my-repository$ git push --set-upstream origin new-branch
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote: 
remote: Create a pull request for 'new-branch' on GitHub by visiting:
remote:      https://github.com/gitHuser/my-repository/pull/new/new-branch
remote: 
To https://github.com/gitHuser/my-repository
 * [new branch]      new-branch -> new-branch
branch 'new-branch' set up to track 'origin/new-branch'.
```

11. Back on GitHub, check your repository to see if the new branch and edited README.md are now also on the remote repository.
12. Using the GitHub web interface, create a pull request for your ```new-branch```.
13. Follow the prompts on GitHub to compare the changes between the main branch and the new branch, merge the pull request, and delete the new branch.
14. Back in the binder terminal interface, update your local copy of the remote repository with the updated remote repository: ```git pull``` 

```
jovyan@jupyter:~/my-repository$ git pull
remote: Enumerating objects: 6, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (4/4), 1.24 KiB | 1.24 MiB/s, done.
From https://github.com/gitHuser/my-repository
   24a46f9..eef8faa  main       -> origin/main
Updating 24a46f9..eef8faa
Fast-forward
 README.md | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```