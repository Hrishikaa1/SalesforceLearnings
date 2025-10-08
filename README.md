# SalesforceLearnings
this repository will contain all the basics of Salesforce Learning

 🧭 1. Cloning a Repository

git clone <repository_url>

 Creates a local copy of a remote repository.  
**Example:**

git clone https://github.com/hrishika/git-practice.git

This downloaded all files and commit history from the remote repository to my local machine.


 📊 2. Checking Status

git status

 Displays the current state of the working directory — what’s modified, staged, or untracked.  
Helps ensure I know exactly what’s going to be committed before I push changes.


 🌿 3. Creating and Switching Branches

git branch <branch_name>

 Creates a new branch for feature development or experimentation.  


git checkout -b <branch_name>

 Creates **and switches** to a new branch in one step.  
**Example:**

git checkout -b feature/update-readme

Now I’m working on a new branch isolated from the main codebase.



 🔄 4. Pulling the Latest Code

git pull origin main

 Fetches and merges the latest changes from the remote repository to my local branch.  
Keeps my local codebase aligned with the team’s work.


 💾 5. Committing and Pushing Changes

git add .

 Stages all modified files for commit.


git commit -m "Updated README with Git command learnings"

 Commits the staged changes with a descriptive message.


git push origin feature/update-readme

 Pushes the committed changes from my local branch to the remote repository.



 📁 Summary
| Command | Description |

| 'git clone' | Copy remote repository to local system |

| 'git status' | Show modified and untracked files |

| 'git branch' | List, create, or delete branches |

| 'git checkout -b' | Create and switch to a new branch |

| 'git pull' | Sync local code with remote |

| 'git add' | Stage changes for commit |

| 'git commit' | Save changes with a message |

| 'git push' | Upload changes to remote |

