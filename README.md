# Linux-Server
```
In this project, I created and connected to a remote server, where I executed various command-line operations using the MobaXterm Ubuntu terminal. These tasks included performing file management activities such as creating, editing, and organizing files, as well as navigating through different directories to manage the server environment efficiently. This process allowed me to gain hands-on experience in working with a remote Linux system and practicing essential server administration skills.
```

## Commands

## Mkdir
```
Here, I began by creating a new directory to store all the project files in an organized manner. After creating the directory, I navigated into it using the cd command. Inside the folder, I initialized a new Git repository with the git init command, which set up version control for tracking changes. Finally, I connected my work to the existing remote repository by cloning it into my local machine using the git clone command, ensuring that I had a complete copy of the project for further development.
```
![](./img/1.mkdri-clone.png)

## creating EC2 instance
```
To begin, I started by creating and setting up my AWS account to access cloud services. Once my account was properly configured, I proceeded to launch a new EC2 instance, which I named Linux-server for easy identification. During the setup process, I also generated a secure SSH key pair (key.pem) that was downloaded to my local machine. This key was essential for provisioning and securely accessing the cloud server. After the instance was successfully created, I copied its assigned public IPv4 address, which I later used in combination with the key.pem file to establish a secure connection to the remote Linux server.
``` 

![](./img/2.IP_add_ec2.png)

## Nav Key
```
Here, I used the cd (change directory) command in the terminal to navigate into the folder on my local machine where the SSH key file (key.pem) was stored. This step ensured that I was in the correct directory before attempting to connect to the remote server using the key.
```
![](./img/3.key_nav.png)

## SSH commmand
```
Here, I executed the command ssh -i "key.pem" ubuntu@<IPaddress> in the terminal to establish a secure connection to my cloud server using the SSH key for authentication. The connection was successful, granting me access to the remote Ubuntu server for further configuration and management
```
![](./img/4.ssh_connecting_ec2.png)

## sudo update
```
Here, I executed the sudo apt update and sudo apt upgrade commands on my local Ubuntu machine to install the latest system updates and security patches. This ensured that the system was fully up-to-date and properly configured before performing any file management and other development tasks.
```
![](./img/5.sudo_update.png)

## sudo install tree command
```
Here, I used the command sudo apt install tree to install the tree utility on my Ubuntu system. This tool allows me to visually display the directory structure of files and folders in a hierarchical tree format, making it easier to navigate and manage the file system.
```
![](./img/6.install_tree.png)

## git status command
```
Here, I first ran the git status command to check the current state of the repository and identify any changes that had been made. Next, I used git add . to stage all modified and newly added files, preparing them for a commit. Finally, I executed the git commit -m "message" command to save these changes to the local repository with a descriptive message documenting the updates.
```
![](./img/7.git-status.png)

## git push cammand
```
Here, I used the git push command to upload and synchronize my finalized and committed changes from my local repository to the remote repository on GitHub, ensuring that the latest version of my work was safely stored and accessible remotely.
```
![](./img/8.push.png)