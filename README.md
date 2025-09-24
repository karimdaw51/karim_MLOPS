# karim_MLOPS Project

3 a. What is the .git directory used for?
The .git directory is the heart of your repository.
It’s a hidden folder that Git creates when you run git init.
It stores all the information Git needs to manage your project’s history, including:
Commits (snapshots of your files at different times).
Branches & tags (pointers to commits).
Configuration files (settings like username/email).
Objects & references (where Git stores actual content and metadata).

11 a Why does git diff now show no output?
Before you added the file, git diff compared working directory ↔ last commit.
After you staged the change, your working directory matches the staging area (no unstaged changes left).
That’s why git diff now shows nothing — there are no uncommitted changes outside the staging area.
b. How to see the staged diff
To view the differences between the staging area ↔ last commit, you must use:
git diff --cached

Working on branch exercise2
