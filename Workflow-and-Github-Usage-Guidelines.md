We will be making extensive use of Github to manage our project.

## Why do we use Github? 

Since we are a team of developers collaborating on a coding project, we need some way to work on the same files simultaneously. We also want to make sure that if Person A and Person B both edit `xyz.js`, we don't accidentally overwrite Person A's edits with Person B's. Git allows us to carefully keep track of what each person edits. We always have one copy of the files ("the master branch") that holds our best edits, and each person works off a copy of the files (their own branch). When you're ready to share your work with everyone else, you "merge" this copy with the master copy. 

## Issues

Tasks will be assigned through Github Issues. Issues can either be open (to-do) or closed (finished). When we make a Pull Request and associate it with an Issue, merging the Pull Request will close the issue. 

## Branches and Starting Work

- When you are ready to start working on something for the first time, make a new branch using: `git branch <branch-name>`. We have some rules for branch names:
  - Prefix the  name with the issue number that it's related to. For example, if you're working on Issue #365, then your branch name should look something like `365/add-submit-page`. 
  - Separate words with hyphens (kebab case). 
  - Keep it descriptive and clear!
- Make sure you switch to this branch you just made before you start working! Do this with `git checkout <branch-name>`.


## How to Make a Commit

- Make sure you are not on the master branch using `git branch`. This should show you which branch you're on. In general, we never push to the master branch.
- First, add a file using: `git add <filename.file>`. We do this because sometimes we have made changes to many files, and we want to group together a subset of these files that were changed for the same purpose.
  - Note: Sometimes I find that doing this from the command line makes it easy for me to make commit errors. You can download [Github Desktop](https://desktop.github.com/) to visually confirm your edits. I do this a lot recently!
- Then, "commit" the files using: `git commit -m "<message>"`. Replace the message string with a clear and concise description of what you changed. Don't fool around with these messages - it's important that we have the ability to go back and find out where a specific change was made. (Sometimes people will make changes that are mistakes! Git makes it really easy to undo them, if we use Git right).
- Finally, "push" those files with `git push`. Up until now, all of your changes were made locally (on your own computer, and nowhere else). Pushing the files will for the first time make the changes available to everyone else.

## Pull Requests and Finishing Tasks

When you are ready to submit your code for review, you will create a "Pull Request". This is when you officially ask that your code be merged into the master branch. (The name is misleading; it's more of a "push request").

- Make a pull request by clicking on the Pull Requests tab in Github, and select your branch.
- Add a reviewer (Anthony or Meguna) and fill out the message template.
- Publish the pull request.
- Add the corresponding issue (link them) from the sidebar. 
- If the reviewer requests changes, then make them to the same branch. The new commits will appear on that pull request's page. Then, make sure to click the button to ask for another review. 
- If all goes well, merge the branch! You might have to clean up some merge conflicts, depending on the changes (Github will make the process very clear). 

