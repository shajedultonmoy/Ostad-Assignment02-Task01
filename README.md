
# Ostad Assignment 02 Task 01

Step 1: Go to Your Project Folder 

mkdir Ostad-Assignment02-Task01

cd Ostad-Assignment02-Task01

Step 2: Initialize Git The Repository

git init

{This creates a hidden .git folder → Git starts tracking your project.}

Step 3: Add README File

echo "# Ostad Assignment 02 Task 01" > README.md

git add .

git commit -m "Initial commit assignment02"

Step 4: Set Main Branch

git branch -M main


Step 5: Connect My GitHub Repo

git remote add origin https://github.com/shajedultonmoy/Ostad-Assignment02-Task01.git

Step 6: Push Code to GitHub

git push -u origin main

Step 7: Create develop Branch

git checkout -b develop

Then push:

git push -u origin develop

Step 8: Create feature/login Branch

git checkout -b feature/login

Then push:

git push -u origin feature/login

Step 9: Verify All Branches

git branch -a

