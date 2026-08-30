# Git — Step by Step

## Step 1: One-time setup (only once, ever, per computer)
```
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## Step 2: Start tracking a project (only once, per project)
```
git init
```

## Step 3: Connect to GitHub (only once, per project)
```
git remote add origin https://github.com/yourusername/repo-name.git
git push -u origin master
```

---

## Step 4: The loop — repeat this every time you save progress

1. Edit your file in VS Code
2. Save it — Ctrl+S
3. In terminal, run:
```
git add .
```
4. Then:
```
git commit -m "describe what you changed"
```
5. Then:
```
git push
```

That's it. Repeat step 4 every time you finish a chunk of work.

---

## Extra — check-in commands (use anytime, don't change anything)
```
git status          → what's changed since last save
git log --oneline   → history of all your saves
```
