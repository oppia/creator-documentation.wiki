When you are ready to submit your changes, you will have to create and submit a pull request. A pull request lets others know about changes you want to make in a repository. Generally, the process is:
1. Commit changes to your branch and push to the forked repository.
2. From your fork, create and submit a pull request.
3. Discuss and review changes with collaborators and possibly add follow-up commits (amend the pull request).
4. If changes are approved, the pull request is merged and your changes are now incorporated.

## Sync clone
1. Sync your local clone in case the original creator-documentation repository has been changed since you last synced.  
`git checkout develop `  
`git fetch upstream`   
`git merge upstream/develop`   
`git push`

## Make commits
1. If you're not already on your branch, move there:  
`git checkout your-branch-name`
2.  Each commit should be self-contained and have a descriptive commit message that helps other developers understand why the changes were made.  
To actually make the commit and push it to your GitHub fork, run:  
`git commit -a -m "{{YOUR COMMIT MESSAGE HERE}}"`  
`git push origin {{YOUR BRANCH NAME}}`

## Create a pull request
1. Go to your fork on GitHub, select your branch from the dropdown menu, and click "pull request". Ensure that the 'base' repository is the main creator-documentation repo and that the 'base' branch is 'develop'. Add a descriptive title explaining the purpose of the PR (e.g. "Fix typo in creating.rst file.").
2. Click "Create pull request", then immediately check the "Files changed" tab on your PR on GitHub and read it carefully to make sure that the changes are correct (e.g., that you haven't left out important files that should be part of the PR. (If not, please fix this by making additional commits, or by closing this PR and submitting a new one, before requesting a review.) This is a good way to catch obvious errors that would otherwise lead to delays in the review process.
3. Now wait for your changes to get reviewed! 