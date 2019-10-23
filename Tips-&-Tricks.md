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

