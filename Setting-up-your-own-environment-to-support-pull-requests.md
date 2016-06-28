# Setting up your own environment to support pull requests

## Clone kibibit’s project
Go to your development folder and run ```sudo ungit```
This will open up *ungit* in your *browser*. enter `https://github.com/Kibibit/kibibit-code-editor.git` in the clone repository input field.

## Create a branch to work on a specific feature
1. After *ungit* shows you the project tree, create a new feature *branch* by clicking on the `+` sign next to the **master** node and enter feature name separated by dashes
2. Now, to enter that branch, click on it's name (the one you just created) and click `checkout`
  :no_entry:  *IT'S VERY IMPORTANT NOT TO WORK ON THE MASTER BRANCH!*  :no_entry:
  (you can't actually upload your code as long as you're in the master branch)

## Get all external code dependencies
Inside the local clone base folder, run ```sudo npm install``` to install all dependencies.
This will *automatically get FrontEnd Libraries* and compile styling by running the `postinstall` command defined in `package.json`.

## working mode
Run ```sudo gulp```
or `sudo gulp watch` to start all sort of magic! (talk to me for more details). As you work on your files, a lot of magic will happen automatically for you.

## debugging server side!!!
To debug server side, run the following command: `sudo gulp debug`.
 :no_entry:  *MAKE SURE NO INSTANCE EXISTS ALREADY OF KIBIBIT*  :no_entry: