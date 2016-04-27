#GIT
Git is a version control system (VCS), alternatives are CVS, SVN, . Git works with distributed revision control, instead of working copies, everybody has a their own full clone of the repository, which allows faster development. A repository is project of files which are tracked by git. Git tracks change sets and not version, it takes a snapshot but only saves new versions of the files which changed. Git is a command line tool, its open source and based on unix. Github is the company, and a repository hosting service with a graphical interface for git.

# 5 STATES
There are three local states of the project and one remote state: 

1. **Working Copy** _Where you make the code changes_

2. **Staging/Index** _Where you add our changes that you intend to add to the repository, everything on staging will be committed as one change sets_

3. **Local Repository** _A full history of the project with all previous changes_ 

4. **Remote Repository** _Can e.g. be located on Github, which makes it easier to collaborate on a project_
5. **Stash** Where you play around e.g. if you have a bug to fix. You work here while saving the state of your working copy. 

If you wanna work on other repositories you can make a fork, and that copies the repository to another remote repository, when you wanna make changes to it you start by making a remote clone of the repository (clone [repository URL]).  

Working Copy -> (ADD) ->  Staging/Index -> (COMMIT) -> Local Repository -> (PUSH) -> Remote Repository

Remote Repository -> (CLONE/PULL) -> Local Repository -> (CHECKOUT) -> Working Copy

#WORKFLOW
A branch is a pointer to a commit, and potentially a history of change sets, if you committed/push changes on the branch after creating it. In git the default pointer is called master, and this pointer will automatically point to the latest commit on the branch! Unless you create a new pointer (branch), the new pointer can point to other commits. The head pointed to commit on the branch that you are currently working on. 

When you wanna merge your branch into another branch you open a pull-request (for the branch). Normally somebody else will do a code review and thereafter merge or squash merge the branch into another branch. When merging the different commits are integrated in the existing commits based on timestamps - this means that the change set is spread out in the repository history. If you do a squash merge, multiple commits are put into one commit, which means that you will have a "cleaner" history. Another option to keep your project history "clean" is to Rebase the branch, this means that you base your branch on the latest commit on another branch, since other commits could have been made to the other branch, while you worked on your branch.   

Next up!!? -> Githug