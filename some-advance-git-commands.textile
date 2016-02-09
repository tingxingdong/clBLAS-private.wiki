//create a new branch
git checkout -b new_branch
//switch to a existing branch 
git checkout existing_branch

//keep password 
git config --global credential.helper store
//crush 6 commits into one 
git rebase -i HEAD~6

//save existing files not commit yet
git stash save -a (means all)
//see log
git log
//pop back files you save in last command
git stash pop