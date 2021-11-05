Welcome to the caesarShift wiki!

# Caesar.py
This program is written in Python and its goal is to decrypt encrypted flags
# caesarshift.sh
This is a bash Script that will put our flags in a flags.txt file
# createflags.py
Python program that will use CaesarShift to give a randomly generated flags that follow this format CAHSI-AAAAA-#####
# fasttrack.txt
Our wordlist that users can easily modify.

# Instructions for creating new git projects
In the top right corner of GitHub.com, click your profile photo, then click Your profile.
Profile photo
On the top of your profile page, in the main navigation, click  Projects.
Project tab
Click New Project.
New Project button
Type a name and description for your project board.
Fields for project name and description and Create project button
Optionally, to add a template to your project board, use the Template: drop-down menu and click a template.
Drop-down menu showing project board template options
Under "Visibility", choose to make your project board public or private. For more information, see "Changing project board visibility."
Radio buttons to choose project board visibility
Optionally, under Linked repositories, search for a repository you'd like to link to your project board.
Search field to link repositories
Click Create project.
On your new project board, to add your first column, Add a column.
Add a column button on an empty project board
Under "Column name", type the name of the column you want to create.
Type column name
Optionally, under "Automation", select an automation preset using the drop-down menu.
Select preset automation from menu
Select the workflow automations you want to configure for the column.
List of options for automating the column
Click Create column.
Add columns to best suit your workflow.
# How to add to existing projects
Adding a project to GitHub with GitHub CLI
GitHub CLI is an open source tool for using GitHub from your computer's command line. GitHub CLI can simplify the process of adding an existing project to GitHub using the command line. To learn more about GitHub CLI, see "About GitHub CLI."

In the command line, navigate to the root directory of your project.

Initialize the local directory as a Git repository.

git init -b main
To create a repository for your project on GitHub, use the gh repo create subcommand. Replace project-name with the desired name for your repository. If you want your project to belong to an organization instead of to your user account, specify the organization name and project name with organization-name/project-name.

gh repo create project-name
Follow the interactive prompts. Alternatively, you can specify arguments to skip these prompts. For more information about possible arguments, see the GitHub CLI manual.

Pull changes from the new repository that you created. (If you created a .gitignore or LICENSE file in the previous step, this will pull those changes to your local directory.)

git pull --set-upstream origin main
Stage, commit, and push all of the files in your project.

git add . && git commit -m "initial commit" && git push