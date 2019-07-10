1. Create a new branch:

`git checkout -b topic/newbranch`

check all branch:

`git branch`

2. Stage the file for commit to your local repository.

`$ git add .`
`# Adds the file to your local repository and stages it for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.`

3. Commit the file that you've staged in your local repository.

`$ git commit -m "Add existing file"`
`# Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.`

4. Push to the new branch

`$ git push`

If have the msg: fatal: The current branch feature/NEWBRANCH has no upstream branch. To push the current branch and set the remote as upstream, use:

`git push --set-upstream origin newbranch`

5. Goto Github, and merge the two branches


6. If delete wrong file, use this to recover to the former version:

`git reset --hard HEAD`