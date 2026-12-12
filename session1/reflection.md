Q1.  Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.

> Commit history is useful because it allows developers to track changes made to a project over time. If a bug occurs, developers can check previous commits to identify when the problem was introduced. In my practical, I created separate commits for the README file, student information, `.gitignore`, and Session 1 notes. This makes it easier to understand what changes were made and when they happened.



Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.

> Git is a version control tool that runs on my computer and allows me to track changes, create commits, and manage branches. GitHub is an online platform that hosts Git repositories and allows developers to collaborate. In this practical, I used Git to manage my local `scm-lab-evidence` repository. I also used GitHub to store and access the repository online, including my GitHub Skills exercise repository.



Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?

> Using a branch and pull request reduces the risk of introducing errors directly into the main branch. Developers can make changes separately without affecting the main version of the project. The pull request allows the changes to be reviewed before they are merged. This helps identify mistakes early and keeps the main branch more stable.



Q4. State which of your commands changed only your computer and which changed GitHub.

> Commands such as `git init`, `git add`, `git commit`, `git status`, `git diff`, `git log`, and `git switch` changed or managed my local repository on my computer. The `git clone` command downloaded a copy of a repository from GitHub to my computer. Commands such as `git push` uploaded my commits to GitHub, while `git pull` downloaded and integrated changes from GitHub into my local repository.





|Repository| A place where all project files are kept together along with their previous changes.|
|-|-|
|Working tree|The folder where we can access and make changes to our project files.|
|Staging area|A place where we select the changes that we want to save in the next commit.|
|Commit|An action that saves the current changes in the project so we can refer to them later.|
|Branch |A separate version of the project that allows us to work on new changes without affecting the main branch directly.|
|Merge|The process of bringing changes from one branch into another branch.|
|Remote|A repository stored on another platform or server, such as GitHub, that can be connected to our local repository.|
|Push / Pull / Clone|Push sends our commits to GitHub, Pull gets the latest changes and combines them with our local work, while Clone copies a repository from GitHub to our computer.|





