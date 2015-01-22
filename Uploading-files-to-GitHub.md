## Prerequsites
Install the github client from [from here](http://git-scm.com/download/win)

## Initialise a folder
Navigate to a folder and Right Mouse Button > Git Bash
This creates a hidden file within the folder that defines the folder as a [local] git repository. This has to be your first step.

## Create the repo on the AMRC github
Working in your web browser logon to the [AMRC GitHub](http://www.amrcgithub.com/) using your regular username/password.

Create a new repo  by clicking on the down arrow next to you user name near the upper right of the screen.

![new repo](https://github.com/richardbat/evaluationOnly/blob/master/gitNewRepo.JPG)

On the resulting screen give the repo a meaningful name (say myProj) and description. Don't check the "create readme" box
![](https://github.com/richardbat/evaluationOnly/blob/master/gitNewRepo_detail1.JPG)


##Now to link the local repo to the GitHub Repo
Working back now in the bit bash window enter the command

`git remote add origin https://amrcgithub.com/_username_/_myproject.git_`
in order to associate your local (git enabled) folder with the repo on the AMRC GitHub 

## Uploading files 
Still working in the Git Bash this is a 3 stage process of

**git add** : specify 1 or more files to upload (sub folders will be loaded)

**git commit** -m "your message here" : specifies a message to associate with each new/modified file

**git push** origin master : transfers the files to the master branch of the repo [this command require username and password]

      git add sow_draft.doc
      git add blockDiagram.ppt
      git commit -m "First draft of SoW and block diagram"
      git push -u origin master

The push command require you to enter your username / password

You have now synchronised your local folder with the GitHub : Changes to text file can be made locally then re-uploaded (add, commit & push) **OR** made in GitHub afterwhich your local project can be updated with a **git pull** command.