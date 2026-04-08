# Adding this from my local mac system to remember the ssh key generation in the future 


Setting this repository to set up the shh keys from the local machine to the remote git 

Adding my steps which I used to keep my sync with the flow.

I have used mac for this flow came to know that linux was part of mac os so it didn't kill my time for the ease if use while creating this as I can use the same bash commands with the ease of flow unlike the powershell commands :)

# For the ssh key generation I used the ed25519 alogorithm because its small,fast and secure than the old versions

# I say use your local know directory to store your ssh key as they can be secured all in one place and easily accessible 

# Check if you already have the SSH keys in your local machnine for that 


# we use the traditional way like use ls -al ~/.ssh

# if you see a result here great get out of this readme file and save your wondeful time else follow me in the next steps you are going to get cooked further :))

#Step-1: Checking for existing keys
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 Documents % ls -al ~/.ssh
ls: /Users/kumbamsaisriharsha/.ssh: No such file or directory


#Step-2 : Geerating SSH keys

use the folloing command to generate the ssh keys (secure shell keys if wondering what ssh is abbrivate to as )
ssh-keygen -t ed25519 -C "youremail@google.com"

Don't type anything Just press Enter

If asked for Enter passphrase just press enter twice it becomes password-free {I did this because I don't want to remember my password :) }

# you will see a designed flow of character flowing with the shark checksum don't get scared the keys are generated you are good to go

# If you are a curious superman like me wants to see where the hell my keys are just say 
ls -la ~/.ssh

# basically you don't see anything because the keys are hidden inside the . ssh as you were will to see we used the previous command in that you will see

(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 ~ % ls -la ~/.ssh 
total 16
drwx------   4 kumbamsaisriharsha  staff   128 Apr  7 19:32 .
drwxr-x---+ 39 kumbamsaisriharsha  staff  1248 Apr  7 19:32 ..
-rw-------   1 kumbamsaisriharsha  staff   419 Apr  7 19:32 id_ed25519
-rw-r--r--   1 kumbamsaisriharsha  staff   110 Apr  7 19:32 id_ed25519.pub

# Step-3: Copying the public key
where the public version of the key will be storing them in github to create the bridge between our local computer and the git reposiory.

pbcopy < ~/.ssh/id_ed25519.pub

# Testing the connection 
ssh -T git@github.com

The Response:

You will see a message: The authenticity of host 'github.com (IP ADDRESS)' can't be established.

It will ask: Are you sure you want to continue connecting (yes/no/[fingerprint])?

Action: Type yes and press Enter.

If it worked, you will see:

Hi [YourUsername]! You've successfully authenticated, but GitHub does not provide shell access.



# Good we are done generating the ssh keys and adding them to the remote.


# Now if you close the terminal you are done. So don't be an idiot configre it using the ssh agent I used my mac's SSh agent to automatically restore even after restarting my computer 

# Start the agent 
eval "$(ssh-agent -s)"
# Also added this to my Apple key chain don't know what it was gpt said it good so I used this keychain while doing for satisfication ;))
ssh-add --apple-use-keychain ~/.ssh/id_ed25519

# Great journey so far adding the comming which you are seeing in this docs first line from this path 

# At this point I added and made a commit but it didn't work so doing it again step by step for my first commit from this 

# if for any reson the repository is not create go to git site and there create a repositoy with the same name and then you can see all these changes enjoy..!


(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git commit --amend --reset-author --no-edit
[main 583c595] adding my first dumb commit in this project to see its works
 2 files changed, 1 insertion(+)
 create mode 100644 .DS_Store
 create mode 100644 README.md

my local computer added some DS_Store which is not needed that why I started to use the .gitignore to avoid further conflicts

base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % echo ".DS_Store" >> .gitignore
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git add .gitignore
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git rm --cached .DS_Store
rm '.DS_Store'
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git commit -m "Added gitignore and remove syste files"
[main bd5a62f] Added gitignore and remove syste files
 2 files changed, 1 insertion(+)
 delete mode 100644 .DS_Store
 create mode 100644 .gitignore
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % ls
README.md
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git remote add origin git@github.com:SaiSriHarshaKumbam/setup.git
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % ls                
README.md


# At this point setup id done 
# branch was set to main by default but I'm used to master so forced the branch name to change to 
git branch -M master 

# now tried to push the branch to remote but it kicked me again for no reason see if you don't believe me for some permissions 

(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git push -u origin master
ERROR: Repository not found.
fatal: Could not read from remote repository.
Please make sure you have the correct access rights
and the repository exists.

# So I played the find the difference game to see my naked eye said both are sane 
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git remote -v
origin	git@github.com:SaiSriHarshaKumbam/setup.git (fetch)
origin	git@github.com:SaiSriHarshaKumbam/setup.git (push)

# So just copy pasted the same to set to remote origin and it worked 
 (base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git remote set-url origin git@github.com:SaiSriHarshaKumbam/setup.git
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git push -u origin master
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (7/7), 893 bytes | 893.00 KiB/s, done.
Total 7 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:SaiSriHarshaKumbam/setup.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
(base) kumbamsaisriharsha@KUMBAMs-MacBook-Air-2 setup % git branch --v
* master bd5a62f Added gitignore and remove syste files



# That it that how I played with this 

# Ohh I wanted to use vscode my my project and wanted to add it so for that 
# I first opened vscode in the vscode I did command+shift+p and enter "shell command" 

#restart the terminal to see the changes 
then do the following in the terminal " code . " the dot tells vscode to open the current folder which we are in right now.

That's it enjoy!!
