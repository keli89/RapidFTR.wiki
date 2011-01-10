It makes merging a lot easier if your changes are on their own branch. Making a pull request from 'master' means that if you do any more changes, they are added to the merge request and it makes integrating your changes a bit more difficult. An ideal situation is if your changes are commited on top of the most recent version of jorgej/rapidftr master.

The following instructions should enable you to get a fresh copy of jorgej/master, create a dedicated feature branch and put your changes on top of them.

## Before you start

You need to have your own fork of the master repository: [[https://github.com/jorgej/RapidFTR]] and have it cloned locally.

Get the project running locally following the instructions for your OS:
* [[OSX|Install and run RapidFTR on OSX]]
* [[Linux|Install and run RapidFTR on Linux]]
* [[Windows|Install and run RapidFTR on Windows]]


Assumptions: You have origin set as your fork, and upstream set to jorgej/rapidftr
Get the latest from upstream:

```console
   git fetch upstream master -v
```

Make sure you have master checked out

```console
    git checkout master
```

Now go and reset your head to be the same as upstream. WARNING: this will kill your version of master so make sure you dont need it. If you want to keep a backup do:

```console
   git branch old_master
```

Now to reset:

```console
    git reset --hard upstream/master
```

And push to your fork (you have to use --force as now you have changed history!)

```console
    git push origin master --force
```

Now you have completely up to date master you can create a branch for your fix. Give it a good name...

Creates a branch and checks it out:

```console
    git checkout -b BRANCH_NAME_HERE
```
The first time you push, you need to explicitly give the branch name else it won't push the changes:

```console
    git push origin BRANCH_NAME_HERE
```

Now you have to set up your local branch to track the one you just pushed

```console
   git config branch.BRANCH_NAME_HERE.remote origin
   git config branch.BRANCH_NAME_HERE.merge refs/heads/BRANCH_NAME_HERE
```

(I don't know how to do that in a better way - you could use [[this|http://git-wt-commit.rubyforge.org/]] but I haven't tried it)

Now do your changes/feature and push to origin when you need to.

When it is time to make a pull request, go to your branch page  on github (e.g. https://github.com/YOURNAME/RapidFTR/tree/YOURBRANCH). Then you can click "Pull Request", fill in any details and submit it. It will create a pull request from the branch rather than master... meaning that you can continue with other work which wont be included in the pull request.