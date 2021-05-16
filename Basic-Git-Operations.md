There are two choices for usage of version control. The most convenient method is handling it over IntelliJ but you can also prefer traditional way which is Git Bash. 

1. **_About Usage via IntelliJ_**
* You can follow which branch you are in from the bottom right part of IDE's screen. 

![which_branch](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij1.png)

* If you want to switch to another branch, simply select the branch you want to switch and click checkout option. If you want to create a new branch from an existing branch, select that branch and click "New branch from selected ..".

![checkout](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij2.png)

* When you make some changes and want to commit them, you will see the commit button in the upper right window of the screen.

![commit](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij3.png)

* When you click the commit button, commit screen will be opened. You can display your changes from this screen by clicking "Show Diff" option.

![show_diff](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij4.png)

* To make commit, you should enter commit message in this format: #ISSUE_NUMBER + MEANINGFUL EXPLANATION
  * In there, you have two options, you can just commit your changes and push them later OR you can commit and push at the same time. It is your choice.
  * If it is your first commit, it will ask your credentials again. Enter it again.

![git_cred](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij5.png)

* IDE will give a warning as a result of static code analysis, but this situation does not prevent you from committing. You can click "commit" directly.

![commit_warn](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij6.png)

* There is a "Git" tab in the left bottom corner, when you click it, console with Git logs will be opened. You can view your last commit in the logs there.

![git_console](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij7.png)

* At the last stage, in order to push your changes to the remote, just click the push button in the upper right corner.

![push_stage](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/git_intellij8.png)

2. **_About Usage via Git Bash_**

* Create directory for project and open git bash in this directory

![git_bash_open](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/bash1.png)

* To clone the project, get the URL of the project's repo from GitHub.

![git_bash_take_repo_url](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/bash2.png)

* Type the following command into the Git Bash you opened.
  * _git clone GIT_REPO_URL_

![bash_clone](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/bash3.png)

* Enter your credentials for your GitHub account. Then you will see OpenSSH panel.

![git_cred_openssh](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/bash4.png)

* Finally, you will see that the project was cloned your local.

![cloned_project](https://github.com/utkuunalCS/IIFCSD_REPO_DOCS/blob/master/wiki_photos/bash5.png)
 
* When you cloned project to your local, checkout the branch which you will modify. Use this command: _git checkout _RELATED_BRANCH_NAME_

* Other Git commands, you can check [here.](https://git-scm.com/docs/gittutorial)
