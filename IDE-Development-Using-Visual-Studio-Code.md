# Intro

This is a setup for using Visual Studio Code as your development environment.
The notes here assume you're on macOS and a VM is being used for your development.
Even though the setup here was intended to work with server builds, there's nothing preventing it to be used for Desktop builds as well.

# Basics

Download
https://code.visualstudio.com/download

## Keyboard Shortcuts

- Cmd+P: Search for files
- F1/Cmd+Shit+P: List all available VSCode commands
  - Reload window
- Cmd+F: Search
- Shift+Cmd+F: Global search
- Control+~: Terminal toggle

## Configure Auto-Save

Otherwise, you have to save files individually.

https://code.visualstudio.com/docs/editor/codebasics#:~:text=Save%20%2F%20Auto%20Save%23,to%20explicitly%20save%20the%20file.

## Remote Dev Extension
https://code.visualstudio.com/docs/remote/remote-overview

## Remote SSH
https://code.visualstudio.com/docs/remote/ssh-tutorial

Install extension:
```
Name: Remote - SSH
Id: ms-vscode-remote.remote-ssh
Description: Open any folder on a remote machine using SSH and take advantage of VS Code's full feature set.
Version: 0.51.0
Publisher: Microsoft
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh

```
Name: Remote - SSH: Editing Configuration Files
Id: ms-vscode-remote.remote-ssh-edit
Description: Edit SSH configuration files
Version: 0.51.0
Publisher: Microsoft
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh-edit

### Tips

Use a SSH Agent locally for GitHub SSH key forwarding to remote:
- `ssh-add -k`
- `eval "$(ssh-agent -s)"`
- Add to you shell

Confirm it works on a remote terminal in VSCode: `ssh -T git@github.com`

Beware: _No hosts with ports numbers_, configure your local SSH for forwarding alias
Example `~/.ssh/config` alias:
```
Host ide
    HostName localhost
    Port 2222
    ForwardAgent yes
```

# Extensions:
```
Name: C/C++
Id: ms-vscode.cpptools
Description: C/C++ IntelliSense, debugging, and code browsing.
Version: 0.29.0
Publisher: Microsoft
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools

## Debugging C++

Sample configuration for attach:
```
        {
            "name": "(gdb) rserver",
            "type": "cppdbg",
            "request": "attach",
            "program": "/usr/lib/rstudio-server/bin/rserver",
            "processId": "${command:pickProcess}",
            "MIMode": "gdb",
            "logging": { "engineLogging": true, "trace": true, "traceResponse": true },
            "setupCommands": [
                //{
                //    "description": "Follow children",
                //    "text": "-gdb-set follow-fork-mode child",
                //},
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": false
                },
                {
                    "description": "Enable all-exceptions",
                    "text": "-exec \"catch throw\"",
                    "ignoreFailures": true
                }
            ]
        }
 ```

```
Name: CMake Tools
Id: ms-vscode.cmake-tools
Description: Extended CMake support in Visual Studio Code
Version: 1.4.1
Publisher: Microsoft
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools

## GTW:
```
Id: vscjava.vscode-java-pack
Description: Popular extensions for Java development and more.
Version: 0.9.1
Publisher: Microsoft
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack

# Git Support

Built-in is enough for most uses:

<img src="https://user-images.githubusercontent.com/896823/89206982-9e341e00-d57f-11ea-825a-ff9e68040c14.png" width="400" />

Various states:

<img src="https://user-images.githubusercontent.com/896823/89207780-e7d13880-d580-11ea-8432-aba91c21ea4a.png" width="200" />

Remove change from commit:

<img src="https://user-images.githubusercontent.com/896823/89207273-1569b200-d580-11ea-9f45-4ad090bb5d35.png" width="200" />

Add change to commit or revert:

<img src="https://user-images.githubusercontent.com/896823/89207293-21557400-d580-11ea-8257-a4c364951f03.png" width="200" />

## Optional Git Extensions:
```
Name: Git Extension Pack
Id: donjayamanne.git-extension-pack
Description: Popular Visual Studio Code extensions for Git
Version: 0.1.3
Publisher: Don Jayamanne
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=donjayamanne.git-extension-pack

Options with extension:

<img src="https://user-images.githubusercontent.com/896823/89207466-65487900-d580-11ea-82b8-ec72bb775e99.png" width="200" />

Without:

<img src="https://user-images.githubusercontent.com/896823/89207558-8b6e1900-d580-11ea-9ded-1401366712e9.png" width="200" />

# Other Optional Extensions:
```
Name: Project Manager
Id: alefragnani.project-manager
Description: Easily switch between projects
Version: 11.1.0
Publisher: Alessandro Fragnani
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager

```
Name: Restore Git Branch Tabs
Id: gkotas.restore-git-branch-tabs
Description: Remembers and restores which tabs were opened for each git branch.
Version: 0.4.1
Publisher: gkotas
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=gkotas.restore-git-branch-tabs

```
Name: Visual Studio IntelliCode
Id: visualstudioexptteam.vscodeintellicode
Description: AI-assisted development
Version: 1.2.9
Publisher: Microsoft
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=VisualStudioExptTeam.vscodeintellicode

```
Name: Rainbow Brackets
Id: 2gua.rainbow-brackets
Description: A rainbow brackets extension for VS Code.
Version: 0.0.6
Publisher: 2gua
```
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=2gua.rainbow-brackets
