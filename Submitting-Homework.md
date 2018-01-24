# Submitting Homework with GitHub

During the winter camp, you will be required to submit homework with GitHub.

To set up your GitHub account, follow the instructions in the `intro-to-git.pdf` slides, located in Natasha's folder in the repository.

For each homework, you should create a **new branch**. To do this, go to **PowerShell** or **Git Bash** and type

```
git checkout master
git checkout -b "branch-name"
```

Replace `branch-name` with something like `natasha-watkins-homework-1`.

Follow the steps in `intro-to-git.pdf`

1. Make sure you are logged into your GitHub account (replace with your name and email)

```
git config --global user.name "Natasha Watkins"
git config --global user.email "tashawatkins@gmail.com"
```

1. Add your homework files. Put your name in the file name, ie. `natasha-watkins-homework1.ipynb`

   `git add file-name`
1. Commit your changes

   `git commit -m "add homework 1"`
1. Push to GitHub (Replace `branch-name` with your branch name)

   `git push origin branch-name`

1. Create a pull request on GitHub


## Common Errors

**Permission Denied: 403**

You have cloned the **original** repository rather than your **forked** repository. You will need to fix this by:
1. Navigating to your forked repository. Your forked repository can be found by going to your GitHub profile.
1. Clicking **clone or download** and copying the link.
```
git remote set-url origin URL-HERE
```
