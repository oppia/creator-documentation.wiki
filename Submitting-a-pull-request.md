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