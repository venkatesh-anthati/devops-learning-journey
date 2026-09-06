# Git Configuration & Setup

## Configure Git Locally
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main
```

## Create New Repository
```bash
git init
```

## Clone Existing Repository
```bash
git clone <repository-url>
```

## SSH Setup
```bash
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```
Then add public key to GitHub Settings → SSH keys

## Verify Configuration
```bash
git config --global --list
```
