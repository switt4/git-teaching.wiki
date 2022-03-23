#### Configure Git
1. Set your email for commits: ```git config --global user.email "you@example.com"```
2. Set your user name for commits: ```git config --global user.name "Your Name"```
3. Configure git to create new repositories with "main" branch instead of "master" branch: ```git config --global init.defaultBranch main```

```
jovyan@jupyter:~$ git config --global user.email "you@example.com"
jovyan@jupyter:~$ git config --global user.name "Your Name"
jovyan@jupyter:~$ git config --global init.defaultBranch main
```

#### Authentic GitHub via Git command line interface.
1. From terminal prompt type: ```gh auth login```
2. What account do you want to log into? **GitHub.com**
3. What is your preferred protocol for Git operations? **HTTPS**
4. Authenticate Git with your GitHub credentials? **Yes**
5. How would you like to authenticate GitHub CLI? **Login with a web browser**
6. In a web browser on local machine (make sure you are already logged into GitHub): **https://github.com/login/device**
7. Enter one-time code, e.g.: **A0A0-A0A0**

```
jovyan@jupyter:~$ gh auth login
? What account do you want to log into? GitHub.com
? What is your preferred protocol for Git operations? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: 1234-ABCD
Press Enter to open github.com in your browser... 
! Failed opening a web browser at https://github.com/login/device
  exec: "xdg-open,x-www-browser,www-browser,wslview": executable file not found in $PATH
  Please try entering the URL in your browser manually

✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
✓ Logged in as gitUser
```

Note: When authenticating GitHub via Git on your local machine, it probably is better to create and use a personal access token (PAT).