# How to Push to GitHub

## Step 1: Initialize Git
```bash
cd /c/Users/Sneha/devops-learning-journey
git init
```

## Step 2: Configure Git
```bash
git config --global user.name "Venkatesh Goud Anthati"
git config --global user.email "venkateshanthati24@yahoo.com"
```

## Step 3: Add All Files
```bash
git add .
```

## Step 4: Create Commit
```bash
git commit -m "Initial commit: Linux Foundation 10 chapters, Git guides, and learning progress"
```

## Step 5: Add Remote
Create repository on GitHub first at https://github.com/venkatesh-anthati/devops-learning-journey

Then:
```bash
git remote add origin git@github.com:venkatesh-anthati/devops-learning-journey.git
```

## Step 6: Push to GitHub
```bash
git branch -M main
git push -u origin main
```

## Step 7: Verify
Go to https://github.com/venkatesh-anthati/devops-learning-journey and check files are there!
