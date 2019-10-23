Find some tips here on how to solve some common problems.

FETCH AND REBASE FROM RUNBOX7 PROJECT
=====================================

git checkout master                                     #checks out the master branch from my repo
git pull origin master                                  #pull from my repo to sync my master branch
git fetch upstream                                      #fetches the "upstream" (runbox7 oficial repo)
git rebase upstream/master                              #rebases my master with the "upstream"/master branch

                                                                                                                                                                                                                                              
FETCH & REBASE FROM SOMEONE ELSE PROJECT
========================================

git fetch upstream-geir                                 #fetches geir repo updates
git checkout -b hernan604/runbox7-feature-profiles      #create a branch to develop feature
git rebase upstream-geir/runbox7-feature-profiles       #rebase my branch with "upstream-geir"/runbox7-feature-profiles branch

INSTALL REQUIRED PACKAGES
=========================
npm ci


CHECK FOR LINT PROBLEMS
=======================

npm run lint


CHANGE THE COMMIT MESSAGE BECAUSE THEY ARE IN THE WRONG FORMAT
==============================================================

Suppose you made lots of commits with wrong messages and now travis complains that commit messages are in the wrong format.
There are a couple of ways to solve this problem. One way to do this, use git log to list the latest commits and find the last good one. Then reset soft to that commit id. then commit everything again with the correct commit messages.

git log
git reset --soft $commit-id                          #this will "uncommit" but keep the changes until that commit
git status .
git commit -m 'Correct message format' ....

CHANGE THE LAST COMMIT MESSAGE
==============================

If you want to change the last commit message, you can use ammend.

git commit --amend                                 # git will ask the user to enter a new commit message