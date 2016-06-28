# Dependencies you need before you start working on Kibibit
Before setting up the enviroment on your local machine, you need the following tools installed:

- **git**: `sudo apt-get install git`
- **node.js**:

>```Bash
sudo apt-get install nodejs npm
# [Ubuntu] Create a symbolic link for "node" as many Node.js tools use this name to execute.
sudo ln -s /usr/bin/nodejs /usr/bin/node
```

- *install important node packages globally*

>```Bash
sudo npm install -g bower gulp node-inspector ungit
```
*bower -* our package manager for the FrontEnd dependencies.
*gulp -* our build manager. This thing compiles our Sass to CSS, formats our code, and a lot more!
*node-inspector -* definitely the best way to debug node.js BackEnd code. Instructions on how to run in the `gulp-howto`.