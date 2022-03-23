1. Create a new directory: ```mkdir my-first-repository```
2. Change directories to your newly created directory: ```cd my-first-repository```
3. Convert your new directory into a local git repository: ```git init```
4. Add a new markdown Readme file: ```touch README.md```
5. Check the status of your local git repository: ```git status```
- You should see that git has found the new ```README.md``` file but is currently not tracking it.  This means that the ```README.md``` file is still in your working area.

```
jovyan@jupyter:~$ mkdir my-first-repository
jovyan@jupyter:~$ cd my-first-repository/
jovyan@jupyter:~/my-first-repository$ git init
Initialized empty Git repository in /home/jovyan/my-first-repository/.git/
jovyan@jupyter:~/my-first-repository$ touch README.md
jovyan@jupyter:~/my-first-repository$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

6. Add the ```README.md``` to the git staging area: ```git add README.md```
7. Check the status again: ```git status```
- You should now see that the ```README.md``` file is in the git staging area ready to commit to the local repository.

```
jovyan@jupyter:~/my-first-repository$ git add README.md
jovyan@jupyter:~/my-first-repository$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
```

8. Commit the ```README.md``` file to the local git repository with a commit message: ```git commit -m "Add README.md"```
9. Check the status again: ```git status```
- You should see that the ```README.md``` has been moved from the staging area to the local repository and you have no untracked files and nothing in the staging area.

```
jovyan@jupyter:~/my-first-repository$ git commit -m "Add README.md"
[main (root-commit) 00145ba] Add README.md
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
jovyan@jupyter:~/my-first-repository$ git status
On branch main
nothing to commit, working tree clean
```

10. Check out the history of the repository: ```git log```
- You should see a list of commits documenting the history of the repository.

```
jovyan@jupyter:~/my-first-repository$ git log
commit 00145bae0cb8a4bc5b249aeed253b382a5825187 (HEAD -> main)
Author: Your Name <you@example.com>
Date:   Wed Mar 23 16:58:43 2022 +0000

    Add README.md
```
