# Submitting Homework with GitHub

During the winter camp, you will be required to submit homework with GitHub.

To set up your GitHub account, follow the instructions in the `intro-to-git.pdf` slides, located in Natasha's folder in the repository.

For each homework, you should create a **new branch**. To do this, go to **PowerShell** or **Git Bash** and type

```
git checkout master
git checkout -b "branch-name"
```

Replace `branch-name` with something like `your-name-homework-1`.

Then complete your homework and add it to the `Homework` folder of the teacher's folder.

Follow the steps in `intro-to-git.pdf`

1. Make sure you are logged into your GitHub account (replace with your name and email)

```
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

1. Add your homework files

   `git add <file-name>`
1. Commit your changes

   `git commit -m "add homework 1"`
1. Push to GitHub (Replace `branch-name` with your branch name)

   `git push origin branch-name`


## Common Errors

**Permission Denied: 403**

You have cloned the **original** repository rather than your **forked** repository. You will need to fix this by copying the URL of your forked repository, located in the upper left corner.

Your forked repository can be found here: https://github.com/YOUR-GITHUB-USERNAME?tab=repositories
```
git remote set-url origin URL-HERE
```
