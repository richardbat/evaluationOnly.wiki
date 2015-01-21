## Prerequsites
Install the github client from ...enter link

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

git remote add origin https://amrcgithub.com/_username_/_myproject.git_
in order to associate your local (git enabled) folder with the repo on the AMRC GitHub 

## uploading files 
Still working in the Git Bash this is a 3 stage process of
   1. add       e.g   git add SoW_draft.doc
                      git add blockDiagram.pdf
   2. commit    e.g   git  commit -m "First draft of SoW and block diagram"
   3. push      e.g.  git push -u origin master [this command require username and password]

