
vscode 中使用 docker container

## 新建目录 

```
.devcontainer
.devcontainer/devcontainer.json
```

更新 `devcontainer.json` 内容：

```
// For format details, see https://aka.ms/vscode-remote/devcontainer.json or this file's README at:
// https://github.com/microsoft/vscode-dev-containers/tree/v0.202.3/containers/python-3
{
    "name": "redis-dev",
    "image": "gcc:9.5.0-bullseye",
    // "build": {
    //     "dockerfile": "Dockerfile",
    //     "context": "..",
    //     "args": { 
    //         // Update 'VARIANT' to pick a Python version: 3, 3.9, 3.8, 3.7, 3.6.
    //         // Append -bullseye or -buster to pin to an OS version.
    //         // Use -bullseye variants on local on arm64/Apple Silicon.
    //         "VARIANT": "3.9",
    //         // Options
    //         "NODE_VERSION": "lts/*"
    //     }
    // },
        
    // Configure tool-specific properties.
    "customizations": {
        // Configure properties specific to VS Code.
        "vscode": {
            // Set *default* container specific settings.json values on container create.
            "settings": { 
                "terminal.integrated.profiles.linux": {
                    "bash": {
                        "path": "/bin/bash"
                    }
                }
            },
            
            // Add the IDs of extensions you want installed when the container is created.
            "extensions": [
                // "ms-python.python",
                // "formulahendry.code-runner"
                // "ms-python.vscode-pylance"
            ]
        }
    },
 
    // Use 'forwardPorts' to make a list of ports inside the container available locally.
    // "forwardPorts": [9000],
 
    // Use 'portsAttributes' to set default properties for specific forwarded ports. More info: https://code.visualstudio.com/docs/remote/devcontainerjson-reference.
    // "portsAttributes": {
    //     "9000": {
    //         "label": "Hello Remote World",
    //         "onAutoForward": "notify"
    //     }
    // },
 
    // Use 'otherPortsAttributes' to configure any ports that aren't configured using 'portsAttributes'.
    // "otherPortsAttributes": {
    //         "onAutoForward": "silent"
    // },
 
    // Use 'postCreateCommand' to run commands after the container is created.
    // "postCreateCommand": "pip3 install -r requirements.txt",
 
    // Comment out to connect as root instead. More info: https://aka.ms/vscode-remote/containers/non-root.
    "remoteUser": "root",
    // claws: use this option to run as root in container, else you can not save file because the project is in /root
    "containerUser": "root"
}
```

左下脚重新，reload container 