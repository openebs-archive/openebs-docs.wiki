# Overview 

This page provides instructions on how to contribute to docs. 

### Step 1: Fork the openebs-docs repository.

You can fork from the UI at https://github.com/openebs/openebs-docs

### Step 2: Rebase forked repository with latest changes

```
git clone https://github.com/<forked-repo>/openebs-docs.git
git add upstream https://github.com/openebs/openebs-docs.git
git branch 

git checkout staging
git pull upstream staging
git push
```

### Step 3: Create a local branch from staging

```
git branch <branch-name>
git checkout <branch-name>
git push --set-upstream origin <branch-name>
```

### Step 4: Make changes and test

### Step 5: Push changes and upstream. 

