# 🚀 SSH Key Setup & Git Workflow Guide

This repository serves as a technical log for configuring SSH keys on a Mac and syncing local projects with GitHub. It covers everything from initial generation to streamlining the workflow with VS Code.

> **Environment Note:** Since macOS is Unix-based (BSD), it supports the same Bash commands as Linux, making this flow much more efficient than using Windows PowerShell!

---

## 🔍 Step 0: Check for Existing Keys
Before generating new keys, check if your machine already has a key stored in the hidden `.ssh` directory.

```bash
ls -al ~/.ssh
If keys exist: You will see id_ed25519.pub. Skip to Step 3.

If no directory exists: Proceed to Step 1.

🛠 Step 1: Generate SSH Keys
We use the ED25519 algorithm because it is modern, fast, and more secure than older RSA versions.

Bash
ssh-keygen -t ed25519 -C "kumbamsaisriharsha@gmail.com"
Location: Press Enter to save in the default path (~/.ssh/id_ed25519).

Passphrase: Press Enter twice to keep it password-free for ease of use.

📂 Step 2: Verify and Copy the Public Key
Verify that the private and public keys were created:

Bash
ls -la ~/.ssh
Copy the Public version to your clipboard to bridge your local machine to GitHub:

Bash
pbcopy < ~/.ssh/id_ed25519.pub
🤝 Step 3: Test the Connection
Add the copied key to your GitHub SSH Settings, then run the Handshake test:

Bash
ssh -T git@github.com
Action: Type yes if prompted to verify the host authenticity.

Success: You should see: "Hi SaiSriHarshaKumbam! You've successfully authenticated..."

🤖 Step 4: Configure the SSH Agent
To ensure your Mac automatically remembers this key after a restart, add it to the Apple Keychain.

Bash
# Start the SSH agent
eval "$(ssh-agent -s)"

# Add the key to the Apple Keychain
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
🧹 Step 5: Managing System Files (.gitignore)
macOS creates hidden .DS_Store files that clutter repositories. Use a .gitignore to keep the cloud clean.

Bash
# Add DS_Store to the ignore list
echo ".DS_Store" >> .gitignore

# Remove existing tracked DS_Store files from the Git cache
git rm --cached .DS_Store

# Commit the cleanup
git add .gitignore
git commit -m "Added gitignore and removed system files"
☁️ Step 6: Link to Remote & Push
Ensure a repository named setup exists on GitHub.com. Then, link your local work and push to your preferred branch.

Bash
# Rename local branch to 'master'
git branch -M master

# Link to the remote repository
git remote add origin git@github.com:SaiSriHarshaKumbam/setup.git

# Initial push with upstream (-u) to remember the connection
git push -u origin master
💻 Workflow Tip: VS Code Integration
To open your project folder directly from the terminal, install the VS Code shell command (Cmd+Shift+P -> "Install 'code' command in PATH").

Then, simply run:

Bash
code .
The dot (.) tells VS Code to open the current working directory.

Happy Coding! 🚀