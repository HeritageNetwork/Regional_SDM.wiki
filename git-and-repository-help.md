##### Table of Contents  
[Get copy of repository](#get-the-repository)  
[Helpful git commands](#helpful-git-commands)  
[A simplified PR workflow](#simplified-pr-workflow)  

## Get the repository
<details>
  <summary>expand</summary>

## To create a new instance of the repository so you can start modeling:
### 1. fork the repository
  - If you don't have one already, create a github account (here: https://github.com), log in. 
    - examples here will show username: `empetrum`
  - Navigate back to https://github.com/HeritageNetwork/Regional_SDM, choose `Fork` (button near upper-right). A fork is created in your user space and you'll see something like this in the upper left of the page when you are on the fork:

    ![image showing repo fork](https://github.com/tghoward/images_test/blob/main/emptrum_RegionalSDM_fork.png)

  - Here, at your copy of the repo on github, click the ![Code](https://github.com/tghoward/images_test/blob/main/downloadCodeButton.png) button. 
  - Choose `HTTPS` click the clipboard to copy the path.

### 2. clone your fork on the VM
  - On the computer (or virtual machine) where you'll be doing the modeling, navigate, using Windows Explorer, to the location where you want the new copy of the repository
  - Right-click inside the right panel of Windows Explorer, choose ![Git Bash Here](https://github.com/tghoward/images_test/blob/main/gitBashHere.png). If this option isn't available, install git, see https://github.com/HeritageNetwork/Regional_SDM/wiki/Software
  - now use the HTTPS path you saved (above) to get a copy (clone) of your repository, preface it with `git clone` like this:
  ```
  git clone https://github.com/empetrum/Regional_SDM.git
  ```
  - it should look like this:

![git clone command and results](https://github.com/tghoward/images_test/blob/main/git_clone.png)

  - Now you've got a full copy of the repo, in a folder named 'Regional_SDM' on your workstation. 
  - Type `cd Regional_SDM` to "change directory" into the repository folder. 

### 3. Add some git settings
  - add the HeritageNetwork version of the repo as another "remote"
  - `git remote add upstream https://github.com/HeritageNetwork/Regional_SDM`
```
Tim_Howard@MoBI01 MINGW64 /g/Users/tim_howard/Regional_SDM (main)
$ git remote add upstream https://github.com/HeritageNetwork/Regional_SDM
```
  - make sure you have your user name and email set up in git, as described (last bullet) here (https://github.com/HeritageNetwork/Regional_SDM/wiki/User-Customizations)
  - Passwords and credentials are crazy. This seems like the new way when using HTTPS. 
  - create a personal access token, as described here: 
    https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-token
  - copy and save that token (temporarily if you want), in a text file on your workstation. 
  - apply this setting `git config --global credential.usehttppath true` (allows a credential window popup)


</details>

## Helpful git commands
<details>
  <summary>expand</summary>

  - `git checkout <branch>` gets your files set up for a specific branch. 
```
Tim_Howard@MoBI01 MINGW64 /g/Users/tim_howard/Regional_SDM (main)
$ git checkout terrestrial
Switched to a new branch 'terrestrial'
Branch 'terrestrial' set up to track remote branch 'terrestrial' from 'origin'.
```

  - `git status` tells you where you are and what's going on
```
Tim_Howard@MoBI01 MINGW64 /g/Users/tim_howard/Regional_SDM (terrestrial)
$ git status
On branch terrestrial
Your branch is up to date with 'origin/terrestrial'.

nothing to commit, working tree clean
```
  - `git branch`  tells you what branches are in your repo
```
Tim_Howard@MoBI01 MINGW64 /g/Users/tim_howard/Regional_SDM (terrestrial)
$ git branch
  main
* terrestrial
```
  - `git remote -v`  tells you what remotes you have set up. If you don't see the upstream branch, add it as described in #3 in the section above
```
Tim_Howard@MoBI01 MINGW64 /g/Users/tim_howard/Regional_SDM (terrestrial)
$ git remote -v
origin  https://github.com/empetrum/Regional_SDM.git (fetch)
origin  https://github.com/empetrum/Regional_SDM.git (push)
upstream        https://github.com/HeritageNetwork/Regional_SDM (fetch)
upstream        https://github.com/HeritageNetwork/Regional_SDM (push)

```
</details>

## Simplified PR workflow
<details>
  <summary>expand</summary>

### Overview: make a change, push it to your repo, PR it to HeritageNetwork repo
If you make a change you want to be applied to the main repository (step 1.), follow these steps:
1.   commit the change
1.   push that commit up to your own repo
1.   submit a pull request (PR) on the main repo. An owner 'accepts' the changes and completes the pull
1.   you then pull the updated version of the repo back to your local repository.

Here's a diagram of that workflow

![simplifield workflow (powerpoint)](https://github.com/tghoward/images_test/blob/main/workflow_simplified.png)

Here are the commands. 
1. Make your edit. Here, I'll add a package to the `pkg_check.R` script. 
1. Commit your change. This is easier in RStudio, but showing here using command line. 
    * The command is `git commit -m "update required packages"`. All commits require a message; I've added it here in-line for simplicity.  
    * You first add the change `git add helper/pkg_check.R`, then commit it.\
      (git has autocomplete, so you can actually type `git add h<tab>p<tab>`)\
![git commit example](https://github.com/tghoward/images_test/blob/main/git_commit.png)
1. Using command line, push your change up to your repo on github\ 
    * the command is `git push origin terrestrial` "origin" the your remote repo, "terrestrial" is the branch you are pushing.\
    * when asked for a password, enter your *Personal Access Token*. It should save it and you should be good from now on.\
![git push](https://github.com/tghoward/images_test/blob/main/git_push.png)
1. Now go up to your repo on github, you'll likely see a message like this:\
![recent push notification](https://github.com/tghoward/images_test/blob/main/recent_push_notification.png)
    * click `Compare & pull request`, then make sure the repos and branches are lined up like this, with the HeritageNetwork repo on the left and your repo on the right, and both of them are noting the correct branch. Add a title and comment on your changes.\
![create pull request](https://github.com/tghoward/images_test/blob/main/Pull_request.png)  
    * After filling this out, click the green button: ![pull request button](https://github.com/tghoward/images_test/blob/main/pull_request_button.png)
    * I (and other owners, I think) get a message, we check it out, "approve" it, perhaps have a dialogue, then complete the pull request. 
1. Because the pull is a commit, your local repo is out of sync with the HeritageNetwork repo, so, finally, pull down the current state of the repo to sync up. The command is `git pull upstream terrestrial`\
![git pull upstream](https://github.com/tghoward/images_test/blob/main/git_pull_upstream.png)\
1. Full loop complete!

This is how github diagrams the same workflow (at the repo on github, choose Insights -> Network). The straight yellow line is the terrestrial branch. Another user (Patrick) pulled the current version to his branch (arrow up to blue line), he then made some edits and submitted them back to the terrestrial branch, where they were merged back in (blue arrow down to yellow line).\
![simplifield workflow schema](https://github.com/tghoward/images_test/blob/main/simplified_workflow.png)

The problem with a direct application of this workflow to our needs is that we also make changes to the code that we *do not* want pushed up to the HeritageNetwork repository. That adds extra complexity and requires us to step up to a whole new level.

</details>


## More complex workflow
<details>
  <summary>expand</summary>

How to maintain our custom changes we *don't* want to be pushed up to the Heritage Network repository?

### Overview: maintain a custom branch, make a change, cherry pick that change to your local copy of terrestrial, push it to your repo, PR it to HeritageNetwork repo, as follows:

1.   make a change in 'myProjectRepo'
1.   commit the change
1.   cherry-pick that commit to your local terrestrial branch
1.   push that commit up to your own repo
1.   submit a pull request (PR) on the main repo. An owner 'accepts' the changes and completes the pull
1.   you then pull the updated version of the repo back to your local repository.

Diagramming it: 
![complex workflow (powerpoint)](https://github.com/tghoward/images_test/blob/main/git_workflow_complex.png)

Commands in detail:
1.  For completeness, I'll first make a new branch to keep my project-only modifications in, named `myProj`.\
to do that, use `git checkout -b myProj`. See here for more https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging. \
![git checkout new branch](https://github.com/tghoward/images_test/blob/main/git_checkout_b.png)\
1.  This branch has changes (to script 0, for exammple), that you don't want sent up to the main repo. Commit your changes separately so that the script 0 changes are in one commit (or more) and the change you want is in another commit. Here's an example for doing just that:
    - `git status` to see that two files are changed
    - `git add` and `git commit` to commit the project-specific tweaks
    - `git add` and `git commit` to commit the fix we want pushed up to the main repo
![git commit proj and package changes](https://github.com/tghoward/images_test/blob/main/git_commit_proj_and_package_changes.png)
1.   You need the commit ID for the one you want to push up to the main repo.\
    - Use `git log` for that, and then copy the commit ID (copy-paste is funny in command-line windows)\
    - `q` at the `:` to quit the git log promp\
    - then switch to the terrestrial branch `git checkout terrestrial`\
    - `git cherry-pick` to get pull in the commit.\
![git log](https://github.com/tghoward/images_test/blob/main/git_log.png)\
![git cherry-pick from myProj](https://github.com/tghoward/images_test/blob/main/git_cherrypick_from_myproj.png)\
1.   Now follow the same workflow as above, `git push` to your repo online, do a pull request to the main repo. 
1.   Submit a PR to the main repo
1.   Pull the newly updated repository down to your terrestrial branch
1.   I'll cover getting changes back into your project branch in the next section. 

</details>

## Getting updated versions of repository to your project branch without losing your work!
<details>
  <summary>expand</summary>
There are many options, here are a few:
1. `git cherry-pick` the commits 
1. `git merge` the changes.
1. `git stash` then `git merge` then `git stash pop`
1. Rename your project branch, make a new branch from terrestrial, apply your custom changes onto this new branch. 


</details>
