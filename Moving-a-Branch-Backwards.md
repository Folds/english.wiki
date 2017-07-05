This page is part of the [Plain English](https://github.com/Folds/english/wiki) programming language's [Git Cheat Sheet](https://github.com/Folds/english/wiki/Git-Commands).  
This page shows how to move a local branch name backwards, to an earlier snapshot in the repository.  
You can also [Fast Forward a Local Branch](https://github.com/Folds/english/wiki/Fast-Forwarding-a-Local-Branch), create a [Temp Branch on an Earlier Commit](https://github.com/Folds/english/wiki/Temp-Branch-on-an-Earlier-Commit), or [Push to GitHub](https://github.com/Folds/english/wiki/Pushing-to-GitHub).

**Caution:**  Do not move a branch backwards across a GitHub cloning step.
In other words, it is OK to move branches back and forth within the portion of your local repository's history that is more recent than the last time you cloned to or from GitHub.

Steps 1 - 6 make sure you can get back to where you started.

1. Use `git commit` to commit your work.

2. Use `git status` to verify that your work area is clean.  If not, repeat step 1.

3. Use `git branch -v` and/or `gitk` to confirm that your current work is on a named branch (possibly a topic branch.)

4. If step 3 is not OK, use `gitk` to name a branch at your current work, and repeat step 3.

5. Use `gitk` to find the branch name you want to move.  For example, `move_me`.

6. **Optionally,** use `gitk` to create another branch name at the current location of the branch name you want to move.  For example, `before_move`.

7. Use `gitk` to create a temporary branch name at the location you want to move to.  For example, `temp`.

8. Use `git branch -M <old_name> <new_name>` to rename the temporary branch.  For example, `git branch -M temp move_me`.

9. Use `gitk` or `git branch -v` to confirm that the branch has been moved.

10.  Use `git checkout <branch>` to update your work area, to match whichever branch you want to continue working on.

11. Repeat step 9.