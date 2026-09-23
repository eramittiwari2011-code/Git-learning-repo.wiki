Welcome to the Git-learning-repo wiki!
https://github.com/copilot/share/0a11421c-00a0-8ca4-b911-620ea0f92898


Git is a version control system that tracks changes to files, allowing you to collaborate, review history, and restore earlier versions.

1. git status
Shows the current state of your working directory, including modified, staged, and untracked files.

bash
git status
Example output might indicate:

Files modified but not staged
Files ready to be committed
New untracked files
Use it frequently to see what Git detects.

2. git init
Creates a new Git repository in the current directory.

bash
mkdir my-project
cd my-project
git init
This creates a hidden .git directory containing the repository’s history and configuration.

You can then create files and begin tracking them:

bash
echo "# My Project" > README.md
git status
3. git clone
Downloads an existing repository, including its files and history.

bash
git clone https://github.com/example/my-project.git
This creates a directory named my-project.

You can choose a different local directory name:

bash
git clone https://github.com/example/my-project.git local-project
cd local-project
4. git add
Stages changes for the next commit. Staging lets you choose exactly which changes should be included.

Add one file:

bash
git add README.md
Add several files:

bash
git add index.html styles.css
Add all changed files in the current directory:

bash
git add .
Check what is staged:

bash
git status
5. git commit
Saves staged changes to the repository’s history with a description.

bash
git commit -m "Add project README"
A typical sequence is:

bash
git add README.md
git commit -m "Update README"
Good commit messages briefly describe the change, such as:

bash
git commit -m "Fix login validation"
A commit is local until you push it to a remote repository.

6. git push
Uploads local commits to a remote repository, such as GitHub.

bash
git push
For the first push of a new branch, specify the remote and branch:

bash
git push -u origin main
Here:

origin is the default name for the remote repository
main is the branch being uploaded
-u remembers the relationship, so future pushes can use git push
Example:

bash
git add .
git commit -m "Add homepage"
git push origin main
7. git pull
Downloads changes from a remote repository and integrates them into your current branch.

bash
git pull
You can specify the remote and branch:

bash
git pull origin main
Use git pull before starting work if other people may have changed the repository.

Example:

bash
git pull origin main
# Edit files
git add .
git commit -m "Update documentation"
git push origin main
Typical Git workflow
For an existing project:

bash
git clone https://github.com/example/my-project.git
cd my-project

git pull

# Edit or create files

git status
git add .
git commit -m "Describe the changes"
git push
For a new project:

bash
mkdir my-project
cd my-project
git init

# Create files

git add .
git commit -m "Initial commit"
If you want to upload it to a remote repository, add the remote first:

bash
git remote add origin https://github.com/example/my-project.git
git branch -M main
git push -u origin main
Command summary
Command	Purpose
git status	View the current repository state
git init	Create a new local Git repository
git clone	Copy an existing remote repository
git add	Stage changes for a commit
git commit	Save staged changes to local history
git push	Upload local commits to a remote repository
git pull	Download and integrate remote changes
