In this tutorial we will see how to update the files in our repesority. This manual is intended for use by the team in order to work in a synchronized and orderly manner.

## cloning files 

- First of all, we will start cloning the repesority to PC.
go to the [code page](https://github.com/arik-le/A-Home-For-Every-Child) of the project and click on the greem button in the right side of the screen.
![](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/git%20upload%20tutorial/clone%20button.JPG)
now copy the URL addres and go to the folder you want to clone the repository - it could be any folder you wnat in your computer. open the cmd in the folder you want and put the command: "git clone URL"
 
## uploading files 

for uploading the latest version code please enter(in your PC) to this direction: "..\A-Home-For-Every-Child\code versions" and open new folder with the right version number and copy all the project files from the last version and start to work on the new files that you copied.
- now go to your folder and open the git bash like in the image below.
![](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/git%20upload%20tutorial/openGit%20bash.jpg)
 
after you open the 'git bash' all you need to do is to write a few commands for updating the represority in this order.
- git init - initialized the represority 
- git add . - add all files that you added to repesority
- *git status - you dont have to write this command, this is only for see which files you added
- git commit -m 'version "version number" uploaded by "username"' - upload commit that tell us who is the last person who updating the represority 
- git remote add origin
- git push origin master - this command is push all the new files to the git,wait until it finish.

#### now all your files form your PC now uploaded to git.
#### NOTE: Please be careful not to delete files that are not related to updating the code