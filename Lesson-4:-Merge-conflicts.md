1. Create new branch: ```git branch newer-branch```
2. Switch to new branch: ```git checkout newer-branch```

```
jovyan@jupyter:~/my-first-repository$ git branch newer-branch
jovyan@jupyter:~/my-first-repository$ git checkout newer-branch
Switched to branch 'newer-branch'
```

3. Edit README.md: ```echo "Hola mundo." > README.md```
4. Add edited README.md to new branch staging area: ```git add README.md```
5. Commit edited README.md to new branch: ```git commit -m "Edit README.md"```
6. Check the contents of the README.md file: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ echo "Hola mundo." > README.md
jovyan@jupyter:~/my-first-repository$ git add README.md
jovyan@jupyter:~/my-first-repository$ git commit -m "Edit README.md with Hola mundo"
[newer-branch a3300bb] Edit README.md with Hola mundo
 1 file changed, 1 insertion(+), 3 deletions(-)
jovyan@jupyter:~/my-first-repository$ cat README.md
Hola mundo.
```

7. Switch back to the main branch: ```git checkout main```
8. Edit README.md: ```echo "Hallo Welt." > README.md```
9. Add edited README.md to main branch staging area: ```git add README.md```
10. Commit edited README.md to main branch: ```git commit -m "Edit README.md"```
11. Check contents of README.md file: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ git checkout main
Switched to branch 'main'
jovyan@jupyter:~/my-first-repository$ echo "Hallo Welt." > README.md
jovyan@jupyter:~/my-first-repository$ git add README.md
jovyan@jupyter:~/my-first-repository$ git commit -m "Edit README.md with Hallo Welt"
[main 9ae2f71] Edit README.md with Hallo Welt
 1 file changed, 1 insertion(+), 3 deletions(-)
jovyan@jupyter:~/my-first-repository$ cat README.md
Hallo Welt.
```
12. Check the differences between the new branch and the main branch: ```git diff newer-branch```

```
jovyan@jupyter:~/my-first-repository$ git diff newer-branch
diff --git a/README.md b/README.md
index 1457ec8..37f280b 100644
--- a/README.md
+++ b/README.md
@@ -1 +1 @@
-Hallo Welt.
+Hola mundo.
```

12. Merge new branch into main branch: ```git merge newer-branch```
- Git should give a merge conflict error, as the same line in the README.md file is different in the new branch versus the main branch.

```
jovyan@jupyter:~/my-first-repository$ git merge newer-branch
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

13. Check the contents of the README.md file: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ cat README.md
<<<<<<< HEAD
Hallo Welt.
=======
Hola mundo.
>>>>>>> newer-branch
```

13. Open the README.md file and manually fix the merge conflict to that the README.md file contains "Hola mundo."
14. Check the contents of the README.md file: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ cat README.md
Hola mundo.
```

14. Add edited README.md file to staging area of main branch: ```git add README.md```
15. Commit edited README.md file to main branch: ```git commit -m "Fix merge conflict with README.md"```
16. Check the history of the repository: ```git log```

```
jovyan@jupyter:~/my-first-repository$ git add README.md
jovyan@jupyter:~/my-first-repository$ git commit -m "Fix merge conflict README.md reads Hola mundo"
[main dbbb3ca] Fix merge conflict README.md reads Hola mundo
jovyan@jupyter:~/my-first-repository$ git log
commit dbbb3cae7b56f0ad7f1b8f7716b7421d89f9cde2 (HEAD -> main)
Merge: 9ae2f71 a3300bb
Author: Your Name <you@example.com>
Date:   Wed Mar 23 17:22:37 2022 +0000

    Fix merge conflict README.md reads Hola mundo

commit 9ae2f717e0e61ffc52cd1671b076407b9bc8a516
Author: Your Name <you@example.com>
Date:   Wed Mar 23 17:18:40 2022 +0000

    Edit README.md with Hallo Welt

commit a3300bb37b9422f861e8723167e996d9e057495d (newer-branch)
Author: Your Name <you@example.com>
Date:   Wed Mar 23 17:17:09 2022 +0000

    Edit README.md with Hola mundo

commit 7e5b80e03a8ab0a2ff589634c78334e0d407cf0d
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

16. Check the contents of the README.md file: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ cat README.md
Hola mundo.
```

17. Try re-merging the new branch: ```git merge newer-branch```

```
jovyan@jupyter:~/my-first-repository$ git merge newer-branch
Already up to date.
```

18. Delete the new branch: ```git branch -d newer-branch```

```
jovyan@jupyter:~/my-first-repository$ git branch -d newer-branch
Deleted branch newer-branch (was a3300bb).
```