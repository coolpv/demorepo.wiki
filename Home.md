# GitHub - Terminologies and Simple steps 

## Terminologies : 
**Pull** - Take code from the repository into your local machine 
**Push** - Move code from local machine into Git
**Remote Origin** - Git on the server 
**Clone **- Copy an existing repository on Git into local machine 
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
...\eclipse-workspace\demogit>git status (This gets the current status - In this case showing us that the demorepo is on Master and has no commits and shows details of untracked files)
On branch master
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .classpath
        .project
        .settings/
        pom.xml
        src/
        target/

5 . Add entire project to git : 
...\eclipse-workspace\demogit>git add .  -- adds entire project to git

C:\Users\pkulka10\eclipse-workspace\demogit>git status - when you do this , it shows that you still do not have commits as nothing has been pushed 
On branch master
No commits yet
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .classpath
        new file:   .project
        new file:   .settings/org.eclipse.core.resources.prefs
        new file:   .settings/org.eclipse.jdt.core.prefs
        new file:   .settings/org.eclipse.m2e.core.prefs
        new file:   pom.xml
        new file:   src/main/java/com/qa/libs/TestBase.java
        new file:   src/main/java/com/qa/pages/HomePage.java
        new file:   src/main/java/com/qa/pages/LoginPage.java
        new file:   src/main/java/com/qa/utils/TestUtil.java
        new file:   src/test/java/com/qa/test/LoginTest.java
        new file:   target/classes/com/qa/libs/TestBase.class
        new file:   target/classes/com/qa/pages/HomePage.class
        new file:   target/classes/com/qa/pages/LoginPage.class
        new file:   target/classes/com/qa/utils/TestUtil.class
        new file:   target/test-classes/com/qa/test/LoginTest.class
		
	
		
...pkulka10\eclipse-workspace\demogit>git commit -m "first commit - Selenium code"  -- -m to add comments , commit code to Git
[master (root-commit) 6388a9d] first commit - Selenium code
 16 files changed, 151 insertions(+)
 create mode 100644 .classpath
 create mode 100644 .project
 create mode 100644 .settings/org.eclipse.core.resources.prefs
 create mode 100644 .settings/org.eclipse.jdt.core.prefs
 create mode 100644 .settings/org.eclipse.m2e.core.prefs
 create mode 100644 pom.xml
 create mode 100644 src/main/java/com/qa/libs/TestBase.java
 create mode 100644 src/main/java/com/qa/pages/HomePage.java
 create mode 100644 src/main/java/com/qa/pages/LoginPage.java
 create mode 100644 src/main/java/com/qa/utils/TestUtil.java
 create mode 100644 src/test/java/com/qa/test/LoginTest.java
 create mode 100644 target/classes/com/qa/libs/TestBase.class
 create mode 100644 target/classes/com/qa/pages/HomePage.class
 create mode 100644 target/classes/com/qa/pages/LoginPage.class
 create mode 100644 target/classes/com/qa/utils/TestUtil.class
 create mode 100644 target/test-classes/com/qa/test/LoginTest.class		
 
 
entire git process 
Git init
Git add remote origin <url>
Git status
Git add
Git status
Git commit -m "test comments"
Git push origin master

C:\Users\pkulka10\eclipse-workspace\demogit>git push origin master   - this gives git cred pop up

you have to register SSH key / public key to push
pull does not require SSH key

add ssh key to git - settings -> add ssh key

