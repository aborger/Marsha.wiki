This project requires connecting to many devices. That process can be made easier with VNC Viewer and Visual Studio Code.

## VNC Viewer
VNC Viewer is used for auxiliary machines to run GUI's because they cannot be run through SSH as they require a display connection.

The instructions for setting up VNC Viewer will be written soon.

## Visual Studio Code
Visual Studio Code can be used to remote SSH into devices so files can be easily edited.

The instructions for setting up VS Code remote SSH will be written soon.

## Auto SSH Login
SSH Keys can be used so you are not asked to type in the password each time.

To setup auto login on a windows pc run the following commands in Powershell:

The first step creates a key for your pc.
**This step only needs to be complete once**
```
ssh-keygen
```
After entering the command, you will be asked for a file, and a passphrase for the key. You can leave these blank by pressing enter for both prompts.

Next enter the command to send your ssh-key to the remote device:
```
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh <USER@IP-ADDRESS> "cat >> .ssh/authorized_keys"
```

You can now remote SSH without being prompted for a password.


