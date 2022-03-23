#### Configure Git
1. Set your email for commits: ```git config --global user.email "you@example.com"```
2. Set your user name for commits: ```git config --global user.name "Your Name"```
3. Configure git to create new repositories with "main" branch instead of "master" branch: ```git config --global init.defaultBranch main```

#### Authentic GitHub via Git command line interface.
1. From terminal prompt type: ```gh auth login```
2. What account do you want to log into? **GitHub.com**
3. What is your preferred protocol for Git operations? **HTTPS**
4. Authenticate Git with your GitHub credentials? **Yes**
5. How would you like to authenticate GitHub CLI? **Login with a web browser**
6. In a web browser on local machine (make sure you are already logged into GitHub): **https://github.com/login/device**
7. Enter one-time code, e.g.: **A0A0-A0A0**

Note: When authenticating GitHub via Git on your local machine, it probably is better to create and use a personal access token (PAT).