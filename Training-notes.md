# Training notes for July 12 workshop
## Terms to define

### General
* Version control - see Bret Davidson's slide [3](http://bretdavidson.github.io/dvil_github/index.html#/3) et al.
* [git](https://git-scm.com/) - software for tracking changes; a distributed version control program
* [GitHub](https://github.com) - A company that provides tools for hosting git repositories and managing Git-based projects, in particular GitHub (web hosting) and GitHub Desktop (a graphical tool for use on your computer). GitHub provides tools for issue-tracking, wiki pages, graphs and visualizations of contributions,  membership management, and simple (basic) editing. 

### GitHub-related
* Account - A GitHub account; can be free or paid, allowing public or private sites.
* Organization - A GitHub site (collection of repositories) designed for group collaboration  (??)
* Members - Collaborators in an organizational site.

### Git-related
* Repository - A group of files associated with a project
* Clone (fork, copy) - v., To create a copy of a repository; n., such copy
* Commit - v., To submit your changes (new or edited files) to the repository; per Software Carpentry: to record the current state of a set of files; n., the record of those particular changes.
* Remote repository - The shared repository that holds the project files, the history of changes, etc.
* Local repository - The group of files on one's own computer, i.e, the computer where the actual work (editing, coding, etc.) is done.
* Origin - The particular remote repository that is the source of the files and history in a local repository.
* Underlying files - the files contained in, and managed by, a git repository. Usually, there is one set of files associated with the origin and another associated with the local repository. Use git and GitHub to keep these in sync.
* .git folder - The folder within your local repository that holds the history of changes to your project. On your local computer, look in the folder to which you cloned the repository. You will see this folder (if you have set your machine to display dot files). 

* Branch - Git's way of allowing work to be done by multiple people, or on multiple tasks/topics/issues, simultaneously.
* Master branch - This is the branch with the current accepted version of the files
* Working branch (aka feature branch, topic branch) - a branch from the master in which you add or make changes to files.

* Pull (sync; fetch-plus-merge) - to bring the current state of one repository to your repository, incorporating changes into the existing files. _Before doing any work in your local repository, be sure to pull from the origin: you want to be working on the latest copy of the files!_
* Merge - to combine changes made elsewhere into an existing file; git does a great job of handling conflicts that arise when multiple changes are made to the same file. Sometimes, though, this can get very complicated.
* Push (publish) - To send changes made in one repository to a remote repository. 
* Pull request - A request to a remote repository that changes you've committed in a local branch be merged into the master branch of that repository.
* Staging area - The virtual space in your local repository that holds the work you have done prior to that work being committed to the repository.
* Diff - Comparison of a file at two different points in time.
* Log - The history of changes made to a file.

cf. [Instructional notes] (https://github.com/UCBerkeleyRDM/science-librarian-training/wiki/instructional-notes)  
cf. [Logistical issues] (https://github.com/UCBerkeleyRDM/science-librarian-training/wiki/logistical-issues)
