# Coding Guidelines

Date Created: Oct 18, 2019 10:19 AM

Contributions to this project should aim to follow a uniform Git-workflow so as to reduce friction in the development process by establishing a set of guidelines that all contributors should follow.

The `master` branch will serve as our ***production*** branch. The only code that should ever be merged into the `master` branch is code that is fully complete. Fully complete code should:

- Have strong test coverage
- Introduce ONLY working features/functionality (no broken code)
- Be reviewed by another developer on the team via a [Pull Request](https://help.github.com/en/articles/about-pull-requests)

## General Information

After cloning the repo, `cd` into the repo:

    $ cd parking-project

Check what branch you are on:

    $ git branch

In the output of the above command, the starred branch (`*`) is the branch you are currently on. 

It's good practice to `pull` from the remote repo to make sure you local copy matches the most up-to-date version of the code. The `git pull` command is a combination of the the sequence of `git fetch` and `git merge` actions. i.e, the the following are equivalent:

    $ git pull
    
    // or ...
    
    $ git fetch
    $ git merge

You use `git fetch` when you want a local reference to what everyone is working on. You apply `git merge` if you want to your local copy of the code to match the changes in those references. 

## Git Workflow — Working on a feature

When beginning work on a new feature, begin by ensuring you are on the `master` branch. If you are not, `checkout` the master branch: 

    $ git checkout master

We also want to make sure that the master branch is up-to-date, so we also run the following:

    $ git pull
    
    // or 
    
    $ git fetch
    $ git merge

Depending on the feature/issue you are working on, name the branch something short, but informative:

    $ git checkout -b my-feature-branch

In the above, replace `my-feature-branch` with your branch name. Branch names should be in [kebab case](https://stackoverflow.com/questions/11273282/whats-the-name-for-hyphen-separated-case). Running the above command from the `master` branch creates your feature branch off of the `master` branch. This means that the git history for your feature branch begins with the most up to date history of the `master` branch. 

While working on your branch, make sure to periodically commit your changes. First you should stage your changed files. Provide a space-delimited list of files to `git add`:

    $ git add {path-to-changed-file} {path-to-changed-file} {path-to-changed-file} 

Commit your code with an informative message:

    $ git commit -m "your commit message"

The frequency with which you commit is subjective, but it is recommended that you *[commit often](http://sethrobertson.github.io/GitBestPractices/).* By committing your code at regular intervals of progress, the git history can track your revisions for you. If you make some changes and find that you want to go back to an earlier version of the code, you can find the exact commit you want to begin at by observing the git log:

    $ git log

From the output of the log, find the commit you want to revert to, grab the hash, and then execute the following:

    $ git revert --no-commit {hash}..HEAD
    $ git commit

In the above example, replace `{hash}` with the actual hash of the commit (usually looks like a random string of characters such as: `0766c053`). Thus, your code will reflect the changes you want to keep.

While working in your branch, make sure to stay in sync with upstream changes that might be happening to the remote repo on Github. Other developers might be merging changes to `master` on Github, so you should always make sure your branch stays up-to-date.

While working on your branch (i.e, `git branch` indicates you are on your branch), execute the following:

    $ git checkout master
    $ git pull
    $ git checkout my-feature-branch
    $ git merge master

The above sequence of commands (1) switches to the master branch locally, (2) pulls changes made to the `master` branch from the remote repo (on Github) to your local repo, (3) Switches back to your feature branch, and then (4) merges the most recent changes to the `master` branch to your branch. Executing these commands regularly will make sure that your git history is up-to-date.

The notion of git history is important because when you finish your feature and you are ready to `merge` your changes back to the `master` branch via a pull request, a consistent git history ensures that you avoid *merge conflicts.* 

When your feature is complete and all you changes have been committed, execute the following to push your branch to Github:

    $ git push -u origin my-feature-branch

The above command will push your local branch to the remote repo on Github. Now, when other developers `git pull` or `git fetch`, they will have local references that reflect your branch up to the last commit made before you pushed. 

**Note**: You can push your local branch up to Github at any point, the feature doesn't necessarily need to be done or the code completely functioning  — this might be especially useful if you are working with another developer, and would like them to be able to see your branch. 

Once your feature is working properly with strong test coverage, commit your changes and push up your branch. From the Github UI, you can open a pull request to `merge` your feature branch to the `master` branch (`master` ← `your-feature-branch`). After your code is reviewed and approved by another developer, your changes can be merged. 

After merging your branch to `master` on Github, make sure to delete the branch through the Github UI. Finally, make sure your code is up-to-date with what's now in `master`:

    $ git checkout master
    $ git branch -D my-feature-branch
    $ git pull

The above sequence fo commands will (1) switch to the `master` branch locally, (2) delete the local version of your feature branch, and then (3) pull the changes made to the remote `master` branch on Github to your local master branch. Viola — you've completed a feature and your code is up to date! 

### Merge Conflicts

When pulling or fetching code from the upstream Github repo, if you receive an error like the following:

    $ git merge BRANCH-NAME> Auto-merging styleguide.md
    > CONFLICT (content): Merge conflict in styleguide.md
    > Automatic merge failed; fix conflicts and then commit the result

It means you have to manually edit the files that have been indicated to have merge conflicts, fix the conflicts, and then recommit those files. A merge conflict usually arises when changes were made in the upstream code (within the remote version of the repo on Github) that conflict with the code you are writing. This scenario is common if multiple developers are working on the same file simultaenously — we will try to minimze this as much as possible, but if conflicts do arise, we can easily fix them. 

To learn more about merge conflicts and resolving them, check out: [https://help.github.com/en/articles/resolving-a-merge-conflict-using-the-command-line#targetText=Competing line change merge conflicts,-To resolve a&targetText=For example%2C if you and,try to merge these branches](https://help.github.com/en/articles/resolving-a-merge-conflict-using-the-command-line#targetText=Competing%20line%20change%20merge%20conflicts,-To%20resolve%20a&targetText=For%20example%2C%20if%20you%20and,try%20to%20merge%20these%20branches).
