1. Create a new branch in the local repository: ```git branch new-branch```
2. Switch from the main branch to the new branch: ```git checkout new-branch```

```
jovyan@jupyter:~/my-first-repository$ git branch new-branch
jovyan@jupyter:~/my-first-repository$ git checkout new-branch
Switched to branch 'new-branch'
```

3. Edit the README.md file to add "Hej varlden."
4. Examine the differences between the README.md file in the working area and repository: ```git diff```

```
jovyan@jupyter:~/my-first-repository$ git diff
diff --git a/README.md b/README.md
index da6af35..db89705 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,3 @@
 Hello world.
-Salut le monde.
\ No newline at end of file
+Salut le monde.
+Hej varlden.
\ No newline at end of file
```

5. Add the edited README.md file to the staging area: ``` git add README.md```
6. Commit the README.md file to the new branch: ```git commit -m "Edit README.md"```
7. Switch back to the main branch: ```git checkout main```
8. Check the contents of the README.md file in the main branch: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ git checkout main
Switched to branch 'main'
jovyan@jupyter:~/my-first-repository$ cat README.md
Hello world.
Salut le monde.
```

8. Merge the changes you made in the new branch to the main branch: ```git merge new-branch```

```
jovyan@jupyter:~/my-first-repository$ git merge new-branch
Updating a873956..7e5b80e
Fast-forward
 README.md | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

9. Check to see that the changes were incorporated in the main branch: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ cat README.md
Hello world.
Salut le monde.
Hej varlden.
```

10. Delete the new branch: ```git branch -d new-branch```

```
jovyan@jupyter:~/my-first-repository$ git branch -d new-branch
Deleted branch new-branch (was 7e5b80e).
```

11. Check the history of the repository: ```git log```

```
jovyan@jupyter:~/my-first-repository$ git log
commit 7e5b80e03a8ab0a2ff589634c78334e0d407cf0d (HEAD -> main)
Author: Your Name <you@example.com>
Date:   Wed Mar 23 17:10:29 2022 +0000

    Edit README.md

commit a8739569c3f6d500149dfa95de7c8c238799f3b4
Author: Your Name <you@example.com>
Date:   Wed Mar 23 17:05:31 2022 +0000

    Edit README.md

commit 8bbeab75fa59d5267345ace357411e171d075d93
Author: Your Name <you@example.com>
Date:   Wed Mar 23 17:02:08 2022 +0000

    Edit README.md

commit 00145bae0cb8a4bc5b249aeed253b382a5825187
Author: Your Name <you@example.com>
Date:   Wed Mar 23 16:58:43 2022 +0000

    Add README.md
```