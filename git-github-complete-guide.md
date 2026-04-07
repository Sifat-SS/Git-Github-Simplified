# The Complete Git & GitHub Guide: Zero to Pro

> **A comprehensive, tutorial-style guide for students, programmers, and software engineers.**
> Every concept explains *why* it exists before showing *how* to use it.
> A single running project — a personal portfolio website — is used throughout.

---

## Table of Contents

1. [What is Git & GitHub — and Why Should You Care?](#chapter-1)
2. [Installation & Setup (Windows, Mac, Linux)](#chapter-2)
3. [Authentication: SSH Keys & Personal Access Tokens](#chapter-3)
4. [Core Git Concepts & Mental Models](#chapter-4)
5. [Essential Git Commands (Beginner)](#chapter-5)
6. [Branching & Merging](#chapter-6)
7. [GitHub & Remote Repositories](#chapter-7)
8. [GitHub-Specific Features](#chapter-8)
9. [Intermediate to Advanced Commands](#chapter-9)
10. [GUI Tools](#chapter-10)
11. [Common Errors & Fixes](#chapter-11)
12. [Best Practices & Pro Tips](#chapter-12)

---

<a name="chapter-1"></a>
## Chapter 1: What is Git & GitHub — and Why Should You Care?

### The Problem Git Solves

Imagine you're working on a project. Over a few weeks, your folder looks like this:

```
portfolio/
├── index.html
├── index_backup.html
├── index_final.html
├── index_final_REAL.html
├── index_final_v2.html
└── index_DONT_DELETE.html
```

You've been manually copying files to "save" old versions. You have no idea what changed between versions. You accidentally deleted something three days ago and can't get it back. A teammate overwrote your work. Sound familiar?

**This is exactly the problem Git was designed to solve.**

Git is a **version control system** — a tool that tracks every change ever made to your files, who made it, when, and why. It lets you:

- Travel back in time to any previous state of your project
- Work on multiple features simultaneously without breaking each other
- Collaborate with other developers without overwriting each other's work
- Know *exactly* what changed and *why* between any two points in time

### What is Git?

**Git** is a free, open-source tool that runs on your computer (locally). It was created by Linus Torvalds in 2005 — the same person who created the Linux kernel — because he needed a better way to manage contributions from thousands of developers.

Git tracks your project as a series of **snapshots** (called commits). Each snapshot captures the exact state of all your files at a given moment. You can move forward and backward through these snapshots at any time.

### What is GitHub?

**GitHub** is a website (github.com) that hosts Git repositories on the internet. Think of it this way:

- **Git** is the tool (like Microsoft Word)
- **GitHub** is the cloud storage (like OneDrive or Google Drive)

GitHub adds a social and collaborative layer on top of Git — pull requests for code review, issue trackers, project boards, CI/CD pipelines, and more.

> **Key distinction:** You can use Git without GitHub (e.g., just on your local machine). But you cannot use GitHub without Git.

Other alternatives to GitHub include **GitLab** and **Bitbucket**, but GitHub is by far the most popular.

### Why Git is Non-Negotiable for Developers

- Every professional software team uses version control
- Open source contributions happen through Git & GitHub
- Employers expect you to know it
- It is the single most important tool in a developer's daily workflow, after their code editor

---

<a name="chapter-2"></a>
## Chapter 2: Installation & Setup

### Our Running Project

Throughout this guide, we'll be building a **personal portfolio website**. Every command will be demonstrated on this real project so nothing feels abstract. By the end, you'll have both a working portfolio and full Git knowledge.

---

### Installing Git

#### Windows

**Option 1 — Git for Windows (Recommended for beginners)**

1. Download from: https://git-scm.com/download/win
2. Run the installer. When asked about the default editor, choose **Visual Studio Code** if you have it, or **Notepad** if not.
3. When asked about "Adjusting your PATH environment," select **"Git from the command line and also from 3rd-party software"**.
4. Leave all other options at their defaults.
5. This installs **Git Bash** (a Unix-like terminal) and integrates Git into PowerShell.

**Verify installation — open Git Bash or PowerShell:**
```bash
git --version
# Expected output: git version 2.x.x.windows.x
```

**Option 2 — Windows Subsystem for Linux (WSL)**

For a full Linux experience on Windows:
```powershell
# Run in PowerShell as Administrator
wsl --install
# Then follow the Linux instructions below inside WSL
```

---

#### Mac

**Option 1 — Xcode Command Line Tools (Easiest)**
```bash
xcode-select --install
# A dialog will appear — click Install
git --version
```

**Option 2 — Homebrew (Recommended for developers)**
```bash
# Install Homebrew first if you don't have it
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Then install Git
brew install git
git --version
```

---

#### Linux

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install git -y
git --version
```

**Fedora / RHEL / CentOS:**
```bash
sudo dnf install git -y
```

**Arch Linux:**
```bash
sudo pacman -S git
```

---

### Configuring Git (All Operating Systems)

**Why:** Git attaches your name and email to every commit you make. This is how anyone looking at the project history knows who made what change. This is a one-time setup.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Set your default code editor:**

```bash
# VS Code
git config --global core.editor "code --wait"

# Vim
git config --global core.editor "vim"

# Nano (easiest for beginners)
git config --global core.editor "nano"

# Notepad++ (Windows)
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

**Set the default branch name to `main` (modern standard):**
```bash
git config --global init.defaultBranch main
```

**Verify your configuration:**
```bash
git config --list
# Shows all your config settings
```

**Where is this stored?** In a file called `.gitconfig` in your home directory (`~/.gitconfig` on Mac/Linux, `C:\Users\YourName\.gitconfig` on Windows).

---

### Creating a GitHub Account

1. Go to https://github.com
2. Click **Sign up**
3. Choose a username — this will be public and is part of your developer identity (keep it professional)
4. Verify your email address

---

<a name="chapter-3"></a>
## Chapter 3: Authentication — SSH Keys & Personal Access Tokens

### Why Authentication Matters

When you push code to GitHub, GitHub needs to verify that you are who you say you are. In 2021, GitHub removed support for simple password authentication. Now you must use either **SSH keys** or a **Personal Access Token (PAT)**.

| Method | Best For | How It Works |
|--------|----------|--------------|
| SSH Key | Daily development | A cryptographic key pair — one on your machine, one on GitHub |
| PAT | Scripts, CI/CD, occasional use | A long password-like token you generate on GitHub |

**SSH is recommended for developers** — you set it up once and never think about it again.

---

### Setting Up SSH Keys

#### Step 1: Generate an SSH key pair

**Mac / Linux / Git Bash on Windows:**
```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

When prompted:
- **File location:** Press Enter to accept the default (`~/.ssh/id_ed25519`)
- **Passphrase:** Optionally enter a passphrase for extra security (recommended)

This creates two files:
- `~/.ssh/id_ed25519` — your **private key** (never share this)
- `~/.ssh/id_ed25519.pub` — your **public key** (this goes to GitHub)

#### Step 2: Add the key to the SSH agent

**Mac / Linux:**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Windows (Git Bash):**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Windows (PowerShell):**
```powershell
# Start the ssh-agent service
Get-Service -Name ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

#### Step 3: Copy your public key

**Mac:**
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**Linux:**
```bash
cat ~/.ssh/id_ed25519.pub
# Then manually copy the output
# Or: xclip -sel clip < ~/.ssh/id_ed25519.pub  (if xclip is installed)
```

**Windows (Git Bash):**
```bash
clip < ~/.ssh/id_ed25519.pub
```

#### Step 4: Add the key to GitHub

1. Go to **GitHub → Settings → SSH and GPG keys**
2. Click **New SSH key**
3. Give it a title (e.g., "My Laptop")
4. Paste your public key
5. Click **Add SSH key**

#### Step 5: Test the connection

```bash
ssh -T git@github.com
# Expected: Hi username! You've successfully authenticated...
```

---

### Personal Access Token (PAT) — Alternative to SSH

**Why use a PAT:** Simpler setup for occasional use, required for some automated scripts.

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Click **Generate new token**
3. Set an expiration and select scopes — at minimum, check **repo**
4. Copy the token immediately (you can't see it again)

When Git asks for your password, paste the token instead.

**To save it so you don't have to type it every time:**

**Mac:**
```bash
git config --global credential.helper osxkeychain
```

**Linux:**
```bash
git config --global credential.helper store
# Warning: this stores the token in plaintext. Use with caution.
```

**Windows:**
```bash
git config --global credential.helper manager
# Uses Windows Credential Manager — secure
```

---

<a name="chapter-4"></a>
## Chapter 4: Core Git Concepts & Mental Models

Before typing commands, you need a mental model of how Git works. These concepts underpin *everything*.

---

### The Three Areas

When working with Git, your files live in one of three areas:

```
┌─────────────────────────────────────────────────────────┐
│                    YOUR COMPUTER                        │
│                                                         │
│  ┌──────────────┐   git add   ┌──────────────┐          │
│  │   Working    │ ──────────> │   Staging    │          │
│  │  Directory   │             │   Area       │          │
│  │              │ <────────── │  (Index)     │          │
│  │ (your files) │  git restore│              │          │
│  └──────────────┘             └──────┬───────┘          │
│                                      │ git commit       │
│                                      ▼                  │
│                               ┌──────────────┐          │
│                               │   Local Repo │          │
│                               │  (.git folder│          │
│                               │  all history)│          │
│                               └──────┬───────┘          │
└──────────────────────────────────────┼──────────────────┘
                                       │ git push
                                       ▼
                              ┌──────────────────┐
                              │   GitHub (Remote)│
                              │   Repository     │
                              └──────────────────┘
```

1. **Working Directory** — the actual files on your disk that you edit
2. **Staging Area (Index)** — a preparation zone where you decide *what* goes into your next commit
3. **Local Repository** — the `.git` folder inside your project; stores the entire history

**Why does the staging area exist?** It lets you be precise. Say you changed 10 files but only 3 are ready. You stage just those 3 and commit them, leaving the other 7 out of that commit. This creates clean, logical commits.

---

### Commits — Snapshots, Not Diffs

A **commit** is a snapshot of your entire project at a specific moment. Each commit has:

- A unique **hash** (ID) — like `a3f2c1d` — generated from the content
- A **message** describing what changed
- A **parent** (the commit that came before it)
- The **author** and **timestamp**

```
o───o───o───o───o    (each o is a commit)
        ↑
     You are here (HEAD)
```

---

### Branches — Parallel Timelines

**Why branches exist:** Imagine you're adding a contact form to your portfolio. This might take a week. You don't want half-finished code in your main project the whole time. A branch is an independent line of development — a parallel universe where you can work freely without affecting the main code.

```
main:     o───o───o───────────────o  (merge)
                   \             /
feature:            o───o───o───o
```

The default branch is called **main** (older projects may use **master**).

**HEAD** is a pointer that tells Git which branch and commit you're currently on.

---

### The Repository

A **repository** (repo) is a folder tracked by Git — it contains your project files plus a hidden `.git` folder that stores all the history. You can have:

- **Local repository** — on your machine
- **Remote repository** — on GitHub (or another server)

---

<a name="chapter-5"></a>
## Chapter 5: Essential Git Commands (Beginner)

Let's start building our portfolio project and learn commands as we go.

---

### `git init` — Create a New Repository

**Why:** Turns any regular folder into a Git repository. This is always the first step for a new project.

**Syntax:**
```bash
git init [directory]
```

**Example — starting our portfolio:**
```bash
mkdir my-portfolio
cd my-portfolio
git init
```

**Output:**
```
Initialized empty Git repository in /Users/you/my-portfolio/.git/
```

This creates a hidden `.git` folder. That folder IS your repository — delete it and you delete all history.

**Common mistake:** Running `git init` inside another Git repo (creates a nested repo — almost never what you want). Check if you're already in one with `git status`.

---

### `git clone` — Copy an Existing Repository

**Why:** Instead of starting fresh, you can download an entire repository from GitHub, including its full history.

**Syntax:**
```bash
git clone <url> [folder-name]
```

**Example:**
```bash
# Clone using SSH (recommended)
git clone git@github.com:username/my-portfolio.git

# Clone using HTTPS
git clone https://github.com/username/my-portfolio.git

# Clone into a custom folder name
git clone git@github.com:username/my-portfolio.git portfolio
```

After cloning, the remote is automatically named `origin`.

---

### `git status` — What's Going On Right Now?

**Why:** This is the most-used command in Git. It tells you the current state of your working directory and staging area — which files are new, modified, staged, or untracked.

**Syntax:**
```bash
git status
```

**Example — after creating our first file:**
```bash
echo "<!DOCTYPE html><html><body><h1>My Portfolio</h1></body></html>" > index.html
git status
```

**Output:**
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present
```

**Reading the output:**
- **Untracked** — new file Git has never seen before
- **Modified** — file Git knows about but has been changed since last commit
- **Staged** — file is in the staging area, ready to be committed
- **Clean** — no changes since last commit

**Short status view:**
```bash
git status -s
# ?? index.html   (untracked)
# M  style.css    (modified)
# A  app.js       (staged/added)
```

---

### `git add` — Stage Changes

**Why:** You've made changes, but you're choosing *which* changes to include in the next commit. This gives you precise control over what goes into each snapshot.

**Syntax:**
```bash
git add <file>           # Stage a specific file
git add <folder>         # Stage an entire folder
git add .                # Stage ALL changes in current directory
git add *.html           # Stage all HTML files (wildcard)
git add -p               # Interactive — choose chunks within files
```

**Example — staging our portfolio files:**
```bash
# Create some files
touch index.html style.css about.html

# Stage just index.html
git add index.html

git status
```

**Output:**
```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

Untracked files:
        about.html
        style.css
```

**`git add -p` — the power move:**
This lets you stage specific *lines* within a file — incredibly useful when you made two separate changes to one file and want separate commits.

```bash
git add -p style.css
# Git shows each "hunk" (chunk of changes) and asks: stage this? (y/n/s/q)
```

**Common mistake:** Using `git add .` blindly and staging files you didn't mean to. Always run `git status` after to check what you've staged.

---

### `git commit` — Save a Snapshot

**Why:** This is the actual act of saving your staged changes to the repository's history. Every commit is permanent and traceable.

**Syntax:**
```bash
git commit -m "Your message here"   # Commit with inline message
git commit                          # Opens editor for a longer message
git commit -am "message"            # Stage ALL tracked files and commit (skips git add)
```

**Example:**
```bash
git add .
git commit -m "Add initial portfolio homepage"
```

**Output:**
```
[main (root-commit) a3f2c1d] Add initial portfolio homepage
 3 files changed, 45 insertions(+)
 create mode 100644 index.html
 create mode 100644 style.css
 create mode 100644 about.html
```

**Breaking down the output:**
- `main` — the current branch
- `a3f2c1d` — the commit's unique hash (abbreviated)
- `3 files changed, 45 insertions(+)` — a summary of changes

**Writing good commit messages:**

```
✅ Good:
git commit -m "Add contact form to homepage"
git commit -m "Fix broken navigation link on mobile"
git commit -m "Remove unused CSS from style.css"

❌ Bad:
git commit -m "fix"
git commit -m "changes"
git commit -m "asdfgh"
git commit -m "WIP"
```

The rule: **someone reading your commit message 6 months from now should instantly know what changed and why.**

For more complex commits, use the multi-line format:
```bash
git commit
# Opens your editor. Write:
# First line: short summary (50 chars max)
# Blank line
# Body: explain WHY, not WHAT (the code shows what)
```

**`git commit --amend` — fix your last commit:**
```bash
# Fix the message of your last commit (before pushing!)
git commit --amend -m "Corrected commit message"

# Add a forgotten file to your last commit
git add forgotten-file.html
git commit --amend --no-edit
```

---

### `git log` — View History

**Why:** See every commit ever made — who, when, and why. This is how you understand a project's evolution.

**Syntax:**
```bash
git log                    # Full log
git log --oneline          # Compact — one line per commit
git log --oneline --graph  # Visual branch tree
git log --author="Name"    # Filter by author
git log -n 5               # Show only last 5 commits
git log -- index.html      # Show commits that touched index.html
```

**Example:**
```bash
git log --oneline --graph
```

**Output:**
```
* d4e5f67 Add projects section
* b2c3d45 Add CSS animations
* a3f2c1d Add initial portfolio homepage
```

**Full log example:**
```bash
git log
```
```
commit d4e5f67abc123def456abc123def456abc123def4
Author: Your Name <you@example.com>
Date:   Mon Jan 15 14:23:00 2024 +0600

    Add projects section

    Added a grid layout showcasing 4 portfolio projects
    with links to GitHub and live demos.
```

---

### `git diff` — See Exactly What Changed

**Why:** Before committing, you should know exactly what you're about to save. `git diff` shows line-by-line changes.

**Syntax:**
```bash
git diff                    # Changes in working dir NOT yet staged
git diff --staged           # Changes that ARE staged (ready to commit)
git diff HEAD               # All changes since last commit
git diff a3f2c1d d4e5f67    # Diff between two specific commits
git diff main feature-branch # Diff between two branches
```

**Example:**
```bash
# After modifying index.html
git diff index.html
```

**Output:**
```diff
diff --git a/index.html b/index.html
index 1a2b3c4..5d6e7f8 100644
--- a/index.html
+++ b/index.html
@@ -10,6 +10,7 @@
   <h1>My Portfolio</h1>
-  <p>Welcome to my site.</p>
+  <p>Welcome to my portfolio. I'm a software engineer.</p>
+  <p>Scroll down to see my projects.</p>
 </body>
```

**Reading the diff:**
- Lines starting with `-` were removed (shown in red in terminals)
- Lines starting with `+` were added (shown in green)
- `@@` shows the line numbers of the change

---

### `git restore` — Undo Changes

**Why:** You made a mistake and want to throw away changes to get back to the last committed state.

```bash
git restore index.html          # Discard changes in working directory (DESTRUCTIVE)
git restore --staged index.html # Unstage a file (keeps your changes, just unstages)
```

> ⚠️ `git restore <file>` permanently discards your unsaved changes. There is no undo for this.

---

### `git rm` — Remove Files

**Why:** Deleting a file normally doesn't tell Git to track that deletion. Use `git rm` to delete AND stage the deletion.

```bash
git rm old-file.html          # Delete file and stage the removal
git rm --cached secret.env    # Stop tracking the file but keep it on disk
```

---

<a name="chapter-6"></a>
## Chapter 6: Branching & Merging

### Why Branches?

Imagine you're happy with your portfolio's homepage. Now you want to add:
- A dark mode toggle
- A blog section
- A new contact form

If you work on all three at once on `main`, your code is a mess. If dark mode breaks something, it affects everything. Branches solve this by creating **isolated workspaces**.

```
main:     o───o───o────────────────────o
                   \     branch         /
dark-mode:          o───o───o──────────o
```

Each branch is a lightweight, movable pointer to a commit. Creating one is instant and cheap.

---

### `git branch` — Manage Branches

```bash
git branch                   # List all local branches
git branch -a                # List local AND remote branches
git branch dark-mode         # Create a new branch called dark-mode
git branch -d dark-mode      # Delete branch (safe — won't delete unmerged changes)
git branch -D dark-mode      # Force delete branch
git branch -m old-name new-name  # Rename a branch
```

**Example:**
```bash
git branch
# * main    (the * shows your current branch)

git branch dark-mode
git branch
# * main
#   dark-mode
```

---

### `git switch` / `git checkout` — Change Branches

**Why two commands?** `git checkout` is the old way and does many things (switching branches, restoring files, detaching HEAD). `git switch` (introduced in Git 2.23) is the modern, focused way to change branches.

```bash
# Modern way (recommended)
git switch dark-mode          # Switch to dark-mode branch
git switch -c blog-section    # Create AND switch to new branch

# Old way (still works, widely used)
git checkout dark-mode
git checkout -b blog-section  # Create AND switch
```

**Example — starting work on dark mode:**
```bash
git switch -c dark-mode
# Switched to a new branch 'dark-mode'

# Now make your changes...
echo "body { background: #1a1a1a; color: #fff; }" >> dark.css
git add dark.css
git commit -m "Add dark mode CSS styles"
```

At this point `main` is completely unchanged. Dark mode work is isolated.

---

### `git merge` — Combine Branches

**Why:** Once your feature is done and tested, you merge it back into `main`.

**Syntax:**
```bash
git switch main          # First, go to the branch you're merging INTO
git merge dark-mode      # Merge dark-mode into main
```

**Two types of merges:**

**Fast-forward merge** (no divergence — cleanest):
```
Before:  main: o───o───o
                         \
         dark-mode:       o───o

After:   main: o───o───o───o───o
```
Git simply moves `main` forward. No merge commit needed.

**Three-way merge** (branches diverged):
```
Before:
  main:      o───o───A
                      \
  dark-mode:  o───o───B

After:
  main:      o───o───A───M  (M = merge commit)
                      \ /
  dark-mode:   o───o───B
```
Git creates a **merge commit** that combines both lines of work.

**Example:**
```bash
git switch main
git merge dark-mode
```

**Output (fast-forward):**
```
Updating a3f2c1d..d4e5f67
Fast-forward
 dark.css | 1 +
 1 file changed, 1 insertion(+)
```

---

### Merge Conflicts — When Git Can't Decide

**Why conflicts happen:** Two branches both changed the same lines of the same file. Git doesn't know which version to keep — it asks you to decide.

**Example conflict scenario:**
```bash
# On main, you changed line 5 of index.html to:
<h1>Welcome to My Portfolio</h1>

# On dark-mode branch, you changed the same line to:
<h1>Welcome — Dark Mode Portfolio</h1>

# When you merge, Git shows:
```

```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

**What the conflict looks like in the file:**
```html
<<<<<<< HEAD (current branch — main)
<h1>Welcome to My Portfolio</h1>
=======
<h1>Welcome — Dark Mode Portfolio</h1>
>>>>>>> dark-mode
```

**How to resolve:**
1. Open the file and decide what the final version should be
2. Delete the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Write the correct content
4. `git add index.html`
5. `git commit`

**Result:**
```html
<h1>Welcome to My Portfolio</h1>
```

VS Code shows conflicts with a visual interface and buttons: "Accept Current", "Accept Incoming", "Accept Both" — much easier than editing raw markers.

---

### `git rebase` — Rewrite History

**Why rebase exists:** Merging creates merge commits which can clutter history. Rebase replays your branch's commits *on top of* another branch, producing a cleaner linear history.

```
Before rebase:
  main:      o───o───A
                      \
  feature:             B───C

After rebase (feature onto main):
  main:      o───o───A
                      \
  feature:             B'───C'  (new commits, same changes)
```

```bash
git switch feature-branch
git rebase main        # Replay feature commits on top of latest main
```

**Golden Rule of Rebasing:** ⚠️ **Never rebase commits that have been pushed to a shared remote branch.** Rebasing rewrites history — if others have pulled those commits, you'll cause chaos. Only rebase local, unpublished branches.

**Interactive rebase — the power tool:**
```bash
git rebase -i HEAD~3   # Interactively edit the last 3 commits
```
This opens an editor where you can:
- `pick` — keep the commit as-is
- `squash` — combine with previous commit
- `reword` — change the commit message
- `drop` — delete the commit entirely

---

### Merge vs Rebase — When to Use Each

| Situation | Use |
|-----------|-----|
| Merging a feature into main | `merge` (preserves history) |
| Updating your feature branch with latest main | `rebase` (keeps history clean) |
| Working on a shared branch with others | `merge` (safe) |
| Cleaning up messy local commits before a PR | `rebase -i` |

---

<a name="chapter-7"></a>
## Chapter 7: GitHub & Remote Repositories

### Setting Up Your Remote

**Why remotes:** Your local Git repo exists only on your machine. A remote repository (like on GitHub) is the shared version everyone can access. It's also your backup.

**Create a repo on GitHub:**
1. Go to github.com → click **New repository**
2. Name it `my-portfolio`
3. Keep it empty (no README — we already have local commits)
4. Click **Create repository**

---

### `git remote` — Manage Connections to Remotes

```bash
git remote -v                        # List all remotes with URLs
git remote add origin <url>          # Add a remote called "origin"
git remote remove origin             # Remove a remote
git remote rename origin upstream    # Rename a remote
git remote set-url origin <new-url>  # Change the URL of a remote
```

**"origin" is just a convention** — a nickname for your primary remote. You could name it anything.

**Example — connecting our portfolio to GitHub:**
```bash
# Using SSH (recommended)
git remote add origin git@github.com:yourusername/my-portfolio.git

# Verify
git remote -v
# origin  git@github.com:yourusername/my-portfolio.git (fetch)
# origin  git@github.com:yourusername/my-portfolio.git (push)
```

---

### `git push` — Send Commits to GitHub

**Why:** Share your work with the world (or your team) and back it up remotely.

```bash
git push origin main              # Push main branch to origin
git push                          # Push current branch (if tracking is set up)
git push -u origin main           # Push AND set upstream (do this the first time)
git push --all                    # Push all branches
git push origin --delete feature  # Delete a remote branch
```

**The `-u` flag** sets up tracking so future `git push` and `git pull` commands know where to go without specifying.

**Example:**
```bash
git push -u origin main
```

**Output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (5/5), 512 bytes | 512.00 KiB/s, done.
To github.com:yourusername/my-portfolio.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

---

### `git fetch` — Download Without Merging

**Why:** `git fetch` downloads changes from the remote but does NOT modify your working files. It's a safe way to see what others have done before deciding how to integrate it.

```bash
git fetch origin          # Download all changes from origin
git fetch origin main     # Download only the main branch
git fetch --all           # Download from all remotes
```

After fetching, you can inspect what changed:
```bash
git log origin/main --oneline   # See remote commits
git diff main origin/main        # See what's different
```

---

### `git pull` — Download AND Merge

**Why:** `git pull` = `git fetch` + `git merge`. It's the most common way to update your local branch with remote changes.

```bash
git pull origin main          # Pull and merge main
git pull                      # Pull current branch's tracked remote
git pull --rebase             # Pull and rebase instead of merge (cleaner history)
```

**When to use fetch vs pull:**
- `fetch` + inspect + `merge` — when you want to review changes before integrating
- `pull` — when you trust the remote and want a quick update
- `pull --rebase` — when working on a feature branch and want to stay current with main

---

### Pull Requests (PRs) — The Heart of Collaboration

**Why Pull Requests exist:** On a team, you don't push directly to `main`. Instead, you push to a feature branch and open a **Pull Request** — a formal proposal to merge your changes. This enables:

- **Code review** — teammates read your code before it's merged
- **Discussion** — comments, suggestions, questions on specific lines
- **CI checks** — automated tests run before the merge
- **Audit trail** — the PR is a permanent record of the decision

**Workflow:**
```
1. Create feature branch:     git switch -c add-blog-section
2. Make commits:              git commit -m "Add blog section"
3. Push branch to GitHub:     git push -u origin add-blog-section
4. Open Pull Request on GitHub
5. Teammates review and comment
6. You make changes based on feedback, push more commits
7. PR is approved → merge into main
8. Delete the feature branch
```

**Opening a PR on GitHub:**
1. Go to your repo on GitHub
2. You'll see a banner: "add-blog-section had recent pushes" → click **Compare & pull request**
3. Write a clear title and description: what does this do? why?
4. Request reviewers from the right panel
5. Click **Create pull request**

---

### Forking — Contributing to Others' Projects

**Why fork:** You don't have push access to someone else's repository. Forking creates your own copy of their repo under your GitHub account, where you have full control.

**Fork workflow:**
```
1. Fork the repo on GitHub (click the Fork button)
2. Clone your fork: git clone git@github.com:you/their-project.git
3. Add original repo as upstream: git remote add upstream git@github.com:them/their-project.git
4. Create a branch, make changes, commit
5. Push to your fork
6. Open a Pull Request from your fork to their original repo
```

**Keeping your fork updated:**
```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

---

<a name="chapter-8"></a>
## Chapter 8: GitHub-Specific Features

### GitHub Issues — Track Bugs & Features

**Why:** Issues are GitHub's built-in task/bug tracker. Every bug report, feature request, or question can become an Issue.

**Creating an Issue:**
- Title: clear and specific ("Navigation breaks on mobile below 375px")
- Description: steps to reproduce, expected vs actual behavior, screenshots
- Labels: `bug`, `enhancement`, `documentation`, `help wanted`
- Assignees: who's responsible
- Milestone: which release this belongs to

**Linking Issues to Commits/PRs:**
```bash
git commit -m "Fix mobile navigation layout (closes #42)"
# When this is merged, Issue #42 is automatically closed!
```

Magic keywords: `closes`, `fixes`, `resolves` followed by `#issue-number`

---

### GitHub Actions — Automated CI/CD

**Why:** Manually running tests, building your project, and deploying every time is error-prone and tedious. GitHub Actions automates this — every push can automatically run tests, check code quality, and even deploy your site.

**How it works:** You create YAML files in `.github/workflows/` that define automated pipelines.

**Example — auto-deploy portfolio to GitHub Pages on every push to main:**

```yaml
# .github/workflows/deploy.yml
name: Deploy Portfolio

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

**Example — run tests on every PR:**
```yaml
name: Run Tests

on: [pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm install
      - run: npm test
```

GitHub Actions has a **marketplace** of thousands of pre-built actions for almost anything — linting, security scanning, notifications, and more.

---

### GitHub Pages — Free Static Site Hosting

**Why:** Host your portfolio (or any static website) for free, directly from a GitHub repository.

**Setup:**
1. Go to your repo → **Settings** → **Pages**
2. Under Source, select **Deploy from a branch**
3. Choose `main` branch, `/ (root)` folder
4. Click **Save**

Your site is live at: `https://yourusername.github.io/my-portfolio/`

**Custom domain:**
1. Buy a domain (Namecheap, Google Domains, etc.)
2. In Pages settings, enter your custom domain
3. Add a `CNAME` DNS record pointing to `yourusername.github.io`

---

### GitHub Releases — Version Your Software

**Why:** Releases mark specific versions of your project (v1.0, v2.3.1) and attach downloadable files (compiled binaries, zips). This is how software is formally distributed on GitHub.

**Creating a Release:**
1. Go to your repo → **Releases** → **Create a new release**
2. Click **Choose a tag** → type `v1.0.0` → Create tag
3. Write release notes describing what's new
4. Optionally attach compiled files
5. Click **Publish release**

**Semantic Versioning (SemVer):** The standard format is `MAJOR.MINOR.PATCH`
- `PATCH` (1.0.1): Bug fixes
- `MINOR` (1.1.0): New features, backward compatible
- `MAJOR` (2.0.0): Breaking changes

---

### GitHub Projects — Kanban Boards

**Why:** A project board to visually manage work. Like Trello, but integrated with your Issues and PRs.

**Setup:**
1. Go to your repo → **Projects** → **New project**
2. Choose a template (e.g., Basic Kanban: Todo / In Progress / Done)
3. Add Issues and PRs as cards and drag them through columns

---

### Branch Protection Rules

**Why:** On team projects, you never want someone to push directly to `main` and break production. Branch protection rules enforce rules like:

1. Go to **Settings** → **Branches** → **Add branch ruleset**
2. Apply to `main`
3. Enable:
   - **Require a pull request before merging**
   - **Require approvals** (minimum 1 review)
   - **Require status checks to pass** (tests must be green)
   - **Do not allow force pushes**

Now nobody — not even repo admins — can bypass the PR process.

---

<a name="chapter-9"></a>
## Chapter 9: Intermediate to Advanced Commands

---

### `.gitignore` — Tell Git What to Ignore

**Why this is critical:** Some files should NEVER be committed:
- Secret keys and passwords (`.env` files)
- Build output (`node_modules/`, `dist/`, `__pycache__/`)
- OS files (`.DS_Store`, `Thumbs.db`)
- Editor settings (`.vscode/`, `.idea/`)

If you accidentally commit a secret key, anyone with access to your repo can see it — even after you delete it in a later commit (it's still in history).

**How `.gitignore` works:**

Create a file named `.gitignore` in your project root:

```gitignore
# Dependencies
node_modules/
vendor/

# Environment variables — NEVER commit these
.env
.env.local
.env.production

# Build output
dist/
build/
*.min.js

# OS files
.DS_Store
Thumbs.db
desktop.ini

# Editor files
.vscode/
.idea/
*.swp

# Logs
*.log
npm-debug.log*

# Python
__pycache__/
*.pyc
*.egg-info/
```

**GitHub's collection of `.gitignore` templates:** https://github.com/github/gitignore

**What if you already committed a file you shouldn't have?**
```bash
# Stop tracking it (keeps the file on disk)
git rm --cached .env
echo ".env" >> .gitignore
git add .gitignore
git commit -m "Remove .env from tracking and add to .gitignore"
```

> ⚠️ If the file contained secrets, consider them **compromised**. Rotate your keys immediately — the old ones are visible in Git history.

---

### `git stash` — Temporarily Shelve Work

**Why:** You're in the middle of work on dark mode when your teammate says "there's a critical bug on main, can you fix it now?" You can't commit half-finished work. `git stash` saves your changes temporarily so you can switch contexts.

```bash
git stash                      # Save current changes and clean working dir
git stash push -m "dark mode progress"  # Stash with a description
git stash list                 # See all stashes
git stash pop                  # Restore most recent stash (and remove it)
git stash apply stash@{1}      # Apply a specific stash (keeps it in list)
git stash drop stash@{0}       # Delete a stash
git stash clear                # Delete all stashes
```

**Example:**
```bash
# Half-done work on dark mode
git stash push -m "dark mode in progress"

# Switch to main to fix the bug
git switch main
# Fix the bug...
git commit -m "Fix critical navigation bug"
git push

# Back to dark mode
git switch dark-mode
git stash pop
# Your dark mode changes are back!
```

---

### `git reset` — Undo Commits

**Why:** Sometimes commits need to be undone. `git reset` moves HEAD backward in history.

**Three modes:**

```bash
git reset --soft HEAD~1    # Undo last commit, keep changes STAGED
git reset --mixed HEAD~1   # Undo last commit, keep changes in WORKING DIR (default)
git reset --hard HEAD~1    # Undo last commit, DISCARD all changes (DESTRUCTIVE)
```

```
--soft  → Commit undone, staging area has your changes
--mixed → Commit undone, working directory has your changes (unstaged)
--hard  → Commit undone, changes GONE FOREVER
```

**Examples:**
```bash
# "I need to reword my last commit message" → amend is better, but:
git reset --soft HEAD~1
git commit -m "Better message"

# "I committed to the wrong branch"
git reset --soft HEAD~1   # Undo commit, keep staged changes
git switch correct-branch
git commit -m "Same message"

# "I want to completely throw away my last 3 commits"
git reset --hard HEAD~3   # ⚠️ Permanent. Be sure.
```

> ⚠️ **Never `git reset` commits that have been pushed to a shared remote.** Use `git revert` instead.

---

### `git revert` — Safe Undo for Public History

**Why:** `git reset` rewrites history — dangerous if others have those commits. `git revert` creates a *new* commit that undoes the changes of a previous commit, leaving history intact.

```bash
git revert a3f2c1d      # Create a new commit that undoes a3f2c1d
git revert HEAD         # Revert the most recent commit
git revert HEAD~3..HEAD # Revert last 3 commits
```

```
Before:  o───A───B───C
After:   o───A───B───C───C' (C' undoes C's changes)
```

This is the safe, collaborative way to undo changes that have already been shared.

---

### `git cherry-pick` — Grab a Specific Commit

**Why:** Sometimes a commit on one branch contains a bug fix that you need on another branch right now, without merging the whole branch.

```bash
git cherry-pick a3f2c1d           # Apply one commit to current branch
git cherry-pick a3f2c1d b2c3d45   # Apply multiple commits
git cherry-pick main~2..main      # Apply a range of commits
```

**Example:**
```bash
# On feature branch, you fixed a critical typo
# Commit hash: abc1234

git switch main
git cherry-pick abc1234
# The typo fix is now also on main
```

---

### `git tag` — Mark Important Points

**Why:** Tags mark specific commits permanently — usually for releases. Unlike branches, tags don't move.

```bash
git tag v1.0.0                     # Create a lightweight tag
git tag -a v1.0.0 -m "First release"  # Annotated tag (recommended — includes metadata)
git tag                            # List all tags
git show v1.0.0                    # Show tag details
git push origin v1.0.0             # Push a specific tag
git push origin --tags             # Push all tags
git tag -d v1.0.0                  # Delete a local tag
git push origin --delete v1.0.0    # Delete a remote tag
```

---

### `git blame` — Who Wrote This Line?

**Why:** When you find a confusing line of code, `git blame` tells you who wrote it, when, and in which commit — so you can look up the PR or ask them directly.

```bash
git blame index.html
git blame -L 10,20 index.html   # Only blame lines 10-20
```

**Output:**
```
a3f2c1d (Your Name    2024-01-15 14:23:00 +0600 10) <h1>My Portfolio</h1>
b2c3d45 (Alice Smith  2024-01-18 09:15:00 +0600 11) <p>Software Engineer</p>
```

> In VS Code, the **GitLens extension** shows blame info inline in your editor — much more convenient.

---

### `git bisect` — Find the Commit That Introduced a Bug

**Why:** A feature worked last week and is broken now. There have been 50 commits since. `git bisect` performs a binary search through your history to find the exact commit that broke things.

```bash
git bisect start
git bisect bad              # Current state is broken
git bisect good v1.0.0      # v1.0.0 was working

# Git checks out a middle commit. You test it.
git bisect good             # This commit is fine
git bisect bad              # This commit is broken

# Git keeps narrowing it down until it pinpoints the bad commit
git bisect reset            # When done, return to HEAD
```

---

### `git log` — Advanced Usage

```bash
git log --oneline --graph --all --decorate   # Full visual tree of all branches
git log --since="2 weeks ago"                # Commits from the last 2 weeks
git log --grep="fix"                         # Commits whose message contains "fix"
git log --stat                               # Show file change stats per commit
git log -S "functionName"                    # Commits that changed occurrences of "functionName"
git shortlog -sn                             # Summary: commits per author
```

---

<a name="chapter-10"></a>
## Chapter 10: GUI Tools

### Why Use a GUI?

Command-line Git is the most powerful and universal way to use Git. But GUIs are excellent for:
- Visualizing branch history
- Reviewing diffs before committing
- Resolving merge conflicts
- Onboarding beginners
- Complex operations like interactive rebase

**The best developers use both** — CLI for speed, GUI for visualization.

---

### GitHub Desktop

**Best for:** Beginners and anyone who primarily uses GitHub.

- **Download:** https://desktop.github.com
- **OS:** Windows & Mac (no Linux support)
- **Free**

**What it does well:**
- Extremely simple — designed to hide Git complexity
- Visual diff viewer
- One-click commit, push, pull
- Branch management
- Integrated with GitHub accounts

**What it lacks:** Advanced operations (rebase, cherry-pick, bisect) require the CLI.

---

### VS Code Built-in Git

**Best for:** Developers already using VS Code — zero setup required.

**How to use:**
- The **Source Control** icon in the sidebar (Ctrl+Shift+G / Cmd+Shift+G)
- Shows modified files, staged files, and untracked files
- Click a file to see its diff
- Click `+` to stage, write a message, click ✓ to commit

**Power features:**
- **GitLens extension** (free) — adds inline blame, commit history, PR integration
- **Git Graph extension** — beautiful visual branch tree
- **Merge conflict resolution** — visual buttons for resolving conflicts

**For Windows PowerShell users:** The integrated terminal in VS Code works seamlessly with Git.

---

### GitKraken

**Best for:** Professional teams who want the most powerful GUI experience.

- **Download:** https://www.gitkraken.com
- **OS:** Windows, Mac, Linux ✅
- **Free for public repos; paid for private**

**Standout features:**
- Best-in-class visual commit graph
- Drag-and-drop branch management
- Built-in merge conflict editor with 3-panel view
- Interactive rebase with drag-and-drop
- Built-in PR and issue management (GitHub, GitLab, Bitbucket)
- Team collaboration features

---

### SourceTree

**Best for:** Teams using Bitbucket/Atlassian tools.

- **Download:** https://www.sourcetreeapp.com
- **OS:** Windows & Mac
- **Free**

Good visual history, supports Git and Mercurial, integrates well with Bitbucket.

---

### CLI vs GUI — A Pragmatic Take

| Task | CLI | GUI |
|------|-----|-----|
| Everyday add/commit/push | ✅ Fastest | ✅ Also good |
| Reviewing changes before commit | ⚠️ Readable but verbose | ✅ Much better |
| Resolving merge conflicts | ⚠️ Manual editing | ✅ Visual tools shine |
| Visualizing branch history | ⚠️ Limited (even with --graph) | ✅ Far clearer |
| Cherry-pick, bisect, rebase | ✅ Full power | ⚠️ Varies by tool |
| Working on a remote server | ✅ Only option | ❌ Not available |
| Scripting & automation | ✅ Essential | ❌ Not possible |

---

<a name="chapter-11"></a>
## Chapter 11: Common Errors & Fixes

### Error: "Detached HEAD state"

**What it means:** HEAD is pointing directly at a commit instead of a branch. You can look around but any new commits will be lost when you switch branches.

```
You are in 'detached HEAD' state.
```

**Why it happens:**
```bash
git checkout a3f2c1d    # Checked out a commit directly, not a branch
```

**Fix:**
```bash
# Option 1: Just go back to a branch
git switch main

# Option 2: Save your work by creating a new branch here
git switch -c my-new-branch
```

---

### Error: "Updates were rejected because the remote contains work you do not have"

```
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

**What it means:** Someone else pushed commits to the remote since your last pull. Your local history has diverged.

**Fix:**
```bash
git pull --rebase origin main    # Pull their changes, then replay yours on top
git push origin main             # Now push succeeds
```

Or if you want a merge commit:
```bash
git pull origin main
git push origin main
```

---

### Error: "CONFLICT (content): Merge conflict in file.txt"

**What it means:** Two branches changed the same lines. You must manually resolve.

**Fix:**
1. Open each conflicted file
2. Find and resolve `<<<<<<< / ======= / >>>>>>>` markers
3. Save the file
4. `git add` the resolved file
5. `git commit`

**Tools to help:**
```bash
git mergetool    # Opens your configured merge tool
```

---

### Error: "Permission denied (publickey)"

```
git@github.com: Permission denied (publickey).
```

**What it means:** SSH authentication failed — GitHub doesn't recognize your key.

**Fix:**
```bash
# Check if your key is loaded
ssh-add -l

# If not loaded:
ssh-add ~/.ssh/id_ed25519

# Test the connection
ssh -T git@github.com
```

If the key still isn't recognized, re-add your public key to GitHub Settings → SSH keys.

---

### Error: "Your branch is ahead of origin/main by N commits"

**What it means:** You have local commits not yet pushed to GitHub.

**Fix:**
```bash
git push origin main
```

---

### Error: "Changes not staged for commit"

```
Changes not staged for commit:
  modified: index.html
```

**What it means:** You made changes but haven't staged them.

**Fix:**
```bash
git add index.html    # Stage specific file
# or
git add .             # Stage everything
git commit -m "Your message"
```

---

### Accidentally Committed to the Wrong Branch

```bash
# Move the commit to the correct branch
git log --oneline -1    # Note the commit hash, e.g., abc1234

git switch correct-branch
git cherry-pick abc1234

git switch wrong-branch
git reset --hard HEAD~1   # Remove it from wrong branch
```

---

### Accidentally Deleted a File

```bash
git checkout HEAD -- deleted-file.html   # Restore from last commit
```

---

### Need to Recover a Deleted Branch

```bash
git reflog                  # Find the last commit hash of the deleted branch
git switch -c recovered-branch abc1234  # Recreate the branch from that hash
```

**`git reflog`** is a lifesaver — it tracks every movement of HEAD, even for deleted branches and reset commits. Git keeps this data for 30 days by default.

---

<a name="chapter-12"></a>
## Chapter 12: Best Practices & Pro Tips

### Commit Message Conventions

**The Conventional Commits standard** — widely used in professional projects:

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Types:**
```
feat:     A new feature
fix:      A bug fix
docs:     Documentation changes
style:    Formatting, missing semicolons, etc. (no logic change)
refactor: Code restructure without feature/fix
test:     Adding or updating tests
chore:    Build process, dependencies, tooling
perf:     Performance improvement
```

**Examples:**
```
feat(portfolio): add projects section with grid layout
fix(nav): correct broken mobile navigation at 375px
docs(readme): update installation instructions
refactor(css): extract common button styles into utility classes
chore: update dependencies to latest versions
```

**Rules:**
- Use imperative mood: "Add feature" not "Added feature"
- First line: 50 characters max
- Explain WHY in the body, not WHAT (the diff shows what)
- Reference related issues: `Closes #42`

---

### Branching Strategies

#### Git Flow

Best for: projects with scheduled releases (software products, libraries).

```
main         — production code only. Every commit is a release.
develop      — integration branch for features
feature/*    — individual features (branch from develop)
release/*    — stabilization before production
hotfix/*     — urgent fixes to production (branch from main)
```

```
main:    o──────────────────────────o──────o
          \                        /       |
develop:   o───o───o───o───o───o──o       |
                \       /                 |
feature:         o───o─o         hotfix:  o──o
```

#### GitHub Flow (Simpler)

Best for: web apps with continuous deployment.

```
main         — always deployable
feature/*    — any other work (branch from main, PR to main)
```

Simple rule: `main` is sacred. Everything goes through a PR.

#### Trunk-Based Development

Best for: experienced teams with strong CI/CD.

- Everyone commits to `main` (or very short-lived branches)
- Feature flags hide incomplete features in production
- Requires excellent automated testing

---

### The Perfect Workflow (Day-to-Day)

```bash
# Start your day
git switch main
git pull --rebase origin main      # Get latest

# Start a feature
git switch -c feat/add-dark-mode

# Work in small commits
git add -p                         # Stage thoughtfully
git commit -m "feat: add dark mode CSS variables"

git add -p
git commit -m "feat: implement dark mode toggle button"

# Stay current with main
git fetch origin
git rebase origin/main             # Rebase onto latest main

# Push and open PR
git push -u origin feat/add-dark-mode
# Open PR on GitHub

# After PR is merged
git switch main
git pull
git branch -d feat/add-dark-mode
```

---

### Security Best Practices

1. **Never commit secrets.** Use `.gitignore` for `.env` files. Use environment variables in CI/CD.
2. **Use SSH keys, not passwords.** More secure and more convenient.
3. **Enable 2FA on GitHub.** Settings → Password and authentication.
4. **Sign your commits with GPG.** Proves commits are really from you:
   ```bash
   git config --global commit.gpgsign true
   ```
5. **Review what you're committing.** Always run `git diff --staged` before `git commit`.
6. **Rotate keys if exposed.** If a secret is committed, rotate it immediately — even after deleting it from history.

---

### Useful Aliases — Speed Up Your Workflow

Add these to `~/.gitconfig`:

```ini
[alias]
    st = status
    co = checkout
    sw = switch
    br = branch
    cm = commit -m
    lg = log --oneline --graph --all --decorate
    last = log -1 HEAD
    unstage = restore --staged
    undo = reset --soft HEAD~1
    aliases = config --get-regexp alias
```

Now you can type `git lg` instead of `git log --oneline --graph --all --decorate`.

---

### Code Review Etiquette

**As the PR author:**
- Keep PRs small and focused — one feature per PR
- Write a clear description: what changed, why, how to test it
- Respond to all comments, even if just to acknowledge
- Don't take feedback personally — it's about the code

**As the reviewer:**
- Review the *code*, not the person
- Explain *why* something should change, not just that it should
- Distinguish blocking issues from suggestions
- Approve when satisfied — don't leave people hanging

**PR comment prefixes (convention):**
```
nit: Minor suggestion (non-blocking)
blocking: Must be resolved before merge
question: Just asking, not a change request
suggestion: Take it or leave it
```

---

### The `.git` Folder — What's Inside

```
.git/
├── HEAD           — which branch/commit you're on
├── config         — local repo config
├── objects/       — all commits, files, trees (compressed)
├── refs/          — branch and tag pointers
├── hooks/         — scripts that run on Git events
└── COMMIT_EDITMSG — your last commit message
```

**Git hooks** are powerful for automation:
```bash
# .git/hooks/pre-commit — runs before every commit
#!/bin/sh
npm test   # Prevent commit if tests fail
```

For team-wide hooks (that go in the repo), use **Husky** (JavaScript ecosystem) or **pre-commit** (Python ecosystem).

---

## Quick Reference Card

```
SETUP
git config --global user.name "Name"     Set your name
git config --global user.email "email"   Set your email

BASICS
git init                                 Create a repository
git clone <url>                          Clone a repo
git status                               Check current state
git add <file>                           Stage a file
git add .                                Stage everything
git commit -m "message"                  Commit staged changes
git log --oneline --graph                View history

BRANCHES
git branch                               List branches
git switch -c <name>                     Create & switch branch
git switch <name>                        Switch branch
git merge <branch>                       Merge branch
git rebase <branch>                      Rebase branch
git branch -d <name>                     Delete branch

REMOTE
git remote add origin <url>              Add remote
git push -u origin main                  Push (first time)
git push                                 Push (after tracking set)
git pull                                 Pull & merge
git fetch                                Download without merging

UNDOING
git restore <file>                       Discard working dir changes
git restore --staged <file>              Unstage a file
git commit --amend                       Fix last commit
git revert <hash>                        Safe undo (public)
git reset --soft HEAD~1                  Undo commit, keep staged
git reset --hard HEAD~1                  Undo commit, discard changes

ADVANCED
git stash                                Shelve current work
git stash pop                            Restore stashed work
git cherry-pick <hash>                   Apply one commit
git tag -a v1.0.0 -m "msg"              Create a tag
git blame <file>                         Who wrote each line
git bisect start                         Start binary search for bugs
git reflog                               See all HEAD movements
```

---

## What to Learn Next

You now know Git and GitHub from zero to pro. Here's where to go deeper:

1. **Git internals** — understanding how objects, trees, and blobs work under the hood
2. **Advanced GitHub Actions** — complex CI/CD pipelines, matrix builds, secrets management
3. **Semantic Release** — automate versioning and changelogs from commit messages
4. **Monorepo tooling** — managing multiple packages in one repo (Nx, Turborepo)
5. **Git LFS (Large File Storage)** — tracking large binary files (videos, datasets)
6. **GitOps** — using Git as the single source of truth for infrastructure (ArgoCD, Flux)

---

*This guide was written to take you from zero to production-ready with Git & GitHub. Keep this as a reference, come back to chapters as you need them, and remember: the best way to learn Git is to use it every day. Make commits, make branches, make mistakes — Git is designed to let you recover from almost anything.*
