# To start working with the repo
## Make Sure Git is installed

For macOS, it is already installed

For Linux, it is either already installed, or you can get it from your package manager

For windows use this download link to install it

https://git-scm.com/download/win
## Login To Github

Note: This method is the method I use, but it may be insecure. Do more research before trusting this.
* Go to your GitHub settings
* Go to Developer settings then Personal Access Token
* Create a new Token, and Copy the token
* open terminal and when you want to push to the repo, login using your username and the token


## To Download
* Create New Wpilib project using extension
* Use Template C++ Timed Robot
* open a terminal in the project directory

Run the following commands in the terminal

* git init
* git remote add origin https://github.com/Apophis5006/2022-Rapid-React.git
* git fetch
* git checkout origin/main -ft

# Useful Commands

## How to download updates to repo
Directly to files
* git pull

First to local repo, then to files
* git fetch (for updating local repo)
* git merge (updates files)

## To add files to Github over the Terminal
*  git add -A
*  git commit -m "put the message for the commit here"
*  git push

## To change branch in Terminal
* git checkout [branch name]


