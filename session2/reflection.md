# Session 2 Reflection

### Q1. How do Issues and pull requests together support change control?
Issues record why a change is needed and what success looks like before coding starts. Pull requests act as a review gate that links the code changes back to the Issue (`Closes #1`), keeping a clear record from request to merge.

### Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict happened because `branch-a` and `branch-b` both branched from the same commit and edited the exact same line in `session2/conflict-demo.md` differently. Teams can reduce this by pulling from `main` often, keeping branches short-lived, and coordinating edits on shared files.

### Q3. What would be lost if people merged straight into main without a pull request?
Teams would lose the quality check of peer review and automated tests, letting broken code enter `main` directly. They would also lose the audit trail explaining why a change was approved.
