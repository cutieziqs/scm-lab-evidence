# Session 1 Reflection

### Q1. Why is commit history useful for maintenance?
It acts as a record of every change, showing who did what and when. If a bug appears later, I can check past commits (like `"Add student name to README"`) to find what broke and undo it safely.

### Q2. Difference between Git and GitHub
**Git** is the tool on my computer that tracks code changes locally (used in my `scm-lab-evidence` folder). **GitHub** is the website that hosts my Git folders online so I can share and collaborate (used for the `Introduction to GitHub` exercise and my online repo).

### Q3. What risk does using a branch and Pull Request reduce?
It stops unfinished or broken code from ruining the main working version (`main`). Pull Requests let people check and test changes before merging them in.

### Q4. Which commands changed my computer vs. GitHub?
* **Changed only my computer:** `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git restore`
* **Changed GitHub / synced both:** `git push` (uploaded to GitHub), `git clone` and `git pull` (downloaded from GitHub)

---

### Part 1: Concept Table
| Term | Definition |
| :--- | :--- |
| **Repository** | Project folder plus its full change history. |
| **Working tree** | The files you currently see and edit on your computer. |
| **Staging area** | Waiting list of changes chosen for the next commit. |
| **Commit** | A saved snapshot of your work with a message and date. |
| **Branch** | A separate workspace to build changes safely without touching `main`. |
| **Merge** | Combining changes from two branches together. |
| **Remote** | The online copy of your repository on GitHub (`origin`). |
| **Push / Pull / Clone** | Upload changes / Download changes / Copy a repo for the first time. |
