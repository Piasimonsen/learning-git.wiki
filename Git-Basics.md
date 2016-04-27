#GIT**
is a version control system (VCS), alternatives are CVS, SVN, . Git works with distributed revision control, instead of working copies, everybody has a their own full clone of the repository, which allows faster dev. A repository is project of files which are tracked by git. It tracks change sets and not version, it takes a snapshot but only saves new versions of the files which changed. Git is a command line tool, its open source and based on unix. Github is the company, and a repository hosting service with a graphical interface for git.

# 3 STATES (OR 4 OR 5)
There are three local states of the project and one remote state: 

1. **Working Copy** _Where you make the code changes_

2. **Staging/Index** _Where you add our changes that you intend to add to the repository, everything on staging will be committed as one change sets_

3. **Local Repository** _A full history of the project with all previous changes_ 

4. **Remote Repository** _Can e.g. be located on Github, which makes it easier to collaborate on a project_
5. Stash

If you wanna work on other repositories you can make a fork, and that copies the repository to another remote repository, when you wanna make changes to it you start by making a remote clone of the repository (clone [repository URL]).  


Working Copy -> (ADD) ->  Staging/Index -> (COMMIT) -> Local Repository -> (PUSH and open PULL REQUEST) -> Remote Repository

Remote Repository -> (CLONE/PULL) -> Local Repository -> (CHECKOUT) -> Working Copy

#WORKFLOW
A branch is a pointer to a commit, in git the default pointer is called master, and this pointer will automatically point to the latest commit made! Unless you create a new pointer (branch), the new pointer can point to other commits. The head pointed to commit on the branch that you are currently working on! 

When you wanna merge your changes into another branch you open a pull-request based on your branch. Normally somebody else will do a code review and thereafter merge or squash merge - squash merge means putting multiple commits into one commit. A branch is build on top of on commit, and while you make commits to one branch there might be other commits to the first branch, if you wanna bring these into you branch it is called; rebase. 

Githug?