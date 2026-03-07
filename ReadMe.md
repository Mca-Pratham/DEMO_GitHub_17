Git and GitHub Hands-on Assignment

Objective:
This assignment will help you understand and practice Git and GitHub commands by setting up a
local repository, tracking changes, and collaborating using GitHub.
Task 1: Setting Up Git and GitHub
1. Install Git from Git Download and verify the installation using:
git --version
2. Create a GitHub account at GitHub.
3. Create a new repository named DEMO_GitHub_RollNo (replace RollNo with your actual
roll number).
4. Clone the repository to your local machine using:
git clone &lt;repository_link&gt;

Task 2: Configuring Git Locally
Configure Git globally with your name and email:
git config --global user.name &quot;Your Name&quot;
1. git config --global user.email &quot;your-email@example.com&quot;
2. Verify the configuration:
git config --list

Task 3: Basic Git Commands and File Tracking
1. Navigate to your project folder:
cd DEMO_GitHub_RollNo
2. Create a new file named ReadMe.md and add some content.
3. Check the status of your working directory:
git status
4. Add the file to the staging area:
git add ReadMe.md
5. Commit the changes with a message:
git commit -m &quot;Added ReadMe file&quot;
6. Push the commit to GitHub:
git push origin main

Task 4: Creating and Managing Branches
1. Create a new branch named feature1:
git checkout -b feature1
2. Create a new file feature1.txt and add some content.
Add and commit the new file:
git add feature1.txt
3. git commit -m &quot;Added feature1.txt&quot;
4. Switch back to the main branch:
git checkout main
5. Merge the feature1 branch into main:
git merge feature1
6. Delete the branch after merging:
git branch -d feature1
7. Push the changes to GitHub:
git push origin main

Task 5: Collaborating with GitHub
1. Fork a repository from another user (optional).
2. Clone the forked repository to your local machine.
3. Create a new branch and make some changes.
git remote -v
4. Push the changes and create a Pull Request (PR) on GitHub.
5. Resolve any merge conflicts if they arise.
Remove-Item -Recurse -Force (File name)

Task 6: Undoing Changes
1. Make a change in ReadMe.md and add it to the staging area.
2. Use the following command to unstage the change:
git reset ReadMe.md
3. Commit an incorrect change and undo the last commit:
git reset HEAD~1
4. Check the commit history:
git log
Exit the log using q.

Submission Guidelines:
1. Upload the final repository to GitHub.
2. Share the repository link in your assignment submission portal.
3. Provide screenshots of Git commands execution.
9. git log
View the history of commits in the current branch.

git remote add origin https://github.com/sweety-timscdr/Demo_github_200.git
git remote -v

