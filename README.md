## Git Commands to Remember

---

### Initialize a Folder into a Git Repository

```bash
git init
```

Creates a hidden `.git` folder which stores repository data like commits, history, branches, etc.

---

### Creating a README Markdown File (Optional)

```bash
git add README.md
```

This creates a markdown file that GitHub reads and displays in the UI.
It usually contains instructions or documentation about the repository.

---

### Adding Code Changes (Staging)

**Add a specific file**

```bash
git add <file-name>
```

**Add all files**

```bash
git add .
```

Stages all files for review before committing.

---

### Committing the Changes

```bash
git commit -m "first commit"
```

Stores a snapshot of your work in the current branch.

---

### Git Branch Naming Convention Change

```bash
git branch -M main
```

Renames the current branch to `main`.
`-M` force-renames the branch.
(`master` is discouraged in modern Git practices.)

---

### Linking Local Repo to Remote Repo (SSH / HTTPS)

```bash
git remote add origin https://github.com/coderboy112/new-repo-instructions.git
```

Maps the local repository to the remote GitHub repository so pushes work correctly.
(SSH is recommended for private repositories.)

---

### Pushing the Repository

```bash
git push -u origin main
```

Pushes the local `main` branch to the remote repository.
Always double-check the branch before pushing to avoid accidental overwrites.

---

### Checking the Current Working Branch

```bash
git branch
```

Lists all local branches.
An asterisk (`*`) indicates the active branch.

---

### Creating a New Branch and Switching to It

```bash
git checkout -b <branch-name>
```

**Branch naming convention**

```
feature/email
bugfix/password
update/update-policy
```

---

### Pull Request (PR)

After pushing changes to your branch:

* Create a **Pull Request (PR)** on GitHub
* The reviewer will review and merge your changes into `main`

---

### Delete a Branch After Merge

**Delete local branch**

```bash
git branch -d <branch-name>
```

**Delete remote branch**

```bash
git push origin --delete <branch-name>
```

---

### Sync Local Repo with Remote Main Branch

```bash
git checkout main
git pull
```

Updates your local `main` branch with the latest changes from the remote repository.

---

### Next Steps (Workflow Loop)

1. Create a new branch
2. Work on changes
3. Commit & push
4. Raise PR
5. Merge
6. Delete branch
7. Pull latest `main`
8. Repeat