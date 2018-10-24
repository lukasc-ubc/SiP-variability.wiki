Welcome to the SiP-variability wiki!


GitHub only works with files up to 100 MB.  But they have an extension called LFS - https://github.com/blog/2079-managing-large-files-with-git-lfs

# Installation:

Install it by following: https://git-lfs.github.com/

On OSX, I used MacPorts (ports command), and got an error which was fixed by:
https://github.com/meteor/meteor/issues/7106

and user/password was being asked for on the command line after installing LFS:
https://help.github.com/articles/caching-your-github-password-in-git/

# Adding a large file

You can't easily change a file from a regular file to a large file.  Easiest way is to add a new file.  Steps:
* create a new file (or a copy of a previous one) in the local Git copy
* in terminal, in the file's folder: git lfs track filename.gds
* in GitHub Desktop, commit and Sync. Or in terminal: git add filename.gds; git commit -m 'comment about the file'; git push origin master;

This procedure is only done once; after that, you should be able to make changes normally via GitHub Desktop.

* also, I did: git lfs track 'top*.gds', which will cause all gds files starting with "top" to be marked for LFS storage.


# Git on the terminal:

Using git on the terminal:
* https://www.siteground.com/tutorials/git/commands.htm
* https://www.atlassian.com/git/tutorials/comparing-workflows

## resolving merge conflict:
use git pull to incorporate upstream changes into your repository. it pulls the entire upstream commit history into your local repository and tries to integrate it with your local commits.  The --rebase option tells Git to move all of your commits to the tip of the master branch after synchronizing it with the changes from the central repository

git pull --rebase origin master



