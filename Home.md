# GitHub - Terminologies and Simple steps 

## Terminologies : 
* Pull : Take code from the repository into your local machine 
* Push :  - Move code from local machine into Git
* Remote Origin :  - Git on the server 
* Clone : - Copy an existing repository on Git into local machine 
***
### Commands (in order of execution) 
1. Create a repository on Github ( Home -> Repositories -> New ) and save 
2. On local machine , in Eclipse create a simple Maven Project (ex : DemoGit )
3. Initialize the Git Project 
On the command prompt - change folder to your git project 
ex :cd ...\eclipse-workspace\demogit  -- change folder to git 
add command  : Git init
4. Add Git project on server : 
...\eclipse-workspace\demogit>git remote add origin https://github.com/coolpv/demorepo.git (This step adds the demorepo to the online git version . connection established with remote git and local)
5. Get current Git status on local machine 
...\eclipse-workspace\demogit>git status (This gets the current status - In this case showing us that the demorepo is on Master and has no commits and shows details of untracked files)
6 . Add entire project to git : 
...\eclipse-workspace\demogit>git add .  -- adds entire project to git
7. Commit the project 		
...\eclipse-workspace\demogit>git commit -m "first commit - Selenium code"  -- -m to add comments , commit code to Git
[master (root-commit) 6388a9d] first commit - Selenium code
 16 files changed, 151 insertions(+)
8. Push to master 
...\eclipse-workspace\demogit>git push origin master (this pushes the code to master on remote server)

To successfully login , you will need to create SSH and store in Git settings:

Generation of SSH - [generate SSH key](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)
add ssh key to git - settings -> add ssh key
 
### Entire git process in a nutshell : 
* Git init
* Git add remote origin <url>
* Git status
* Git add
* Git status
* Git commit -m "test comments"
* Git push origin master



