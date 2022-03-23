1. Edit the README.md to add "Hello world."
2. Add the README.md to the staging area: ```git add README.md```
3. Commit the README.md file to the local repository: ```git commit -m "Edit README.md"```
4. Check the status of the repository: ```git status```
- If you are working from the binder, you may see a warning about an untracked file/directory called ```.ipynb_checkpoints```.  It is safe to ignore this warning and leave the file untracked.

```
jovyan@jupyter:~/my-first-repository$ git add README.md
jovyan@jupyter:~/my-first-repository$ git commit -m "Edit README.md"
[main 8bbeab7] Edit README.md
 1 file changed, 1 insertion(+)
jovyan@jupyter:~/my-first-repository$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .ipynb_checkpoints/

nothing added to commit but untracked files present (use "git add" to track)
```

5. Check the contents of the README.md file: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ cat README.md
Hello world.
```

6. Edit the README.md to add "Salut le monde."
7. Look at the difference between the repository and the working area: ```git diff```

```
jovyan@jupyter:~/my-first-repository$ git diff
diff --git a/README.md b/README.md
index 4baf047..da6af35 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
-Hello world.
\ No newline at end of file
+Hello world.
+Salut le monde.
\ No newline at end of file
```

8. Add the edited README.md to the staging area: ```git add README.md```
9. Commit the README.md file to the local repository: ```git commit -m "Edit README.md"```
10. Check the status of the local repository again: ```git status```

```
jovyan@jupyter:~/my-first-repository$ git add README.md
jovyan@jupyter:~/my-first-repository$ git commit -m "Edit README.md"
[main a873956] Edit README.md
 1 file changed, 2 insertions(+), 1 deletion(-)
jovyan@jupyter:~/my-first-repository$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .ipynb_checkpoints/

nothing added to commit but untracked files present (use "git add" to track)
```

11. Check the contents of the README.md file again: ```cat README.md```

```
jovyan@jupyter:~/my-first-repository$ cat README.md
Hello world.
Salut le monde.
```