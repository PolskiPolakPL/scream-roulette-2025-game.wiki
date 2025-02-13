# GitHub Branches
![GitHub branches](https://github.com/user-attachments/assets/77ef4f06-d08f-46dc-9b87-82162e404e23)\
The image above represents the branch layout of this repository. Each branch and their purpose are listed below:
- **main** - The main branch of the repository. There is stored 'finished' product of our collaborative work. It's often used for releases and emergency backups. **No one** should work directly on it and make commits. Also, no other branches than 'Test' and 'preparation-backup' should be directly connected into this branch.
- **Test** - Is the 'pre-main' branch that serves as a testing field for finding bugs and dealing with merge conflicts before merging it into the 'main' branch. Commiting on this branch is also prohibited. However, in an emergency we may create a temporart branch for bug fixes.
- **Developers**/**Artists** - A group branches that not only keeps everything in order but also works simlar to 'Test' at the level of a given group.
- **Dev-*name***/**Art-*name*** - A branch with group's prefix and the developer's name. This branch is assigned to a particular developer and only that developer may work on this branch. Also 'owner' of this branch can create branches from that branch if needed. This is very recomended.
- **Asset-Dump** - A branch created especially for artists to 'dump' and test assets from third party sources. Do **NOT** merge anything with this branch.

## TL;DR Table

| branch's name | May Commit | May branch out | May Merge into |
| ------------- | ---------- | -------------- | -------------- |
| main          | **NO**     | **NO**         | FROM TEST      |
| Test          | **NO**     | EMERGENCY ONLY | Artists/Developers ONLY |
| Developers/Artists | **NO**| EMERGENCY ONLY | YES            |
| Dev/Art-*name* | YES       | YES            | YES            |
| Asset Dump |   ???         |   **NO**       |   **NO**       |
