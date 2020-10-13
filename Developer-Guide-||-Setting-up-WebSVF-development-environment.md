# **Developing WebSVF**


This document describes how to set up your development environment to build and test WebSVF.

## **Development Setup** #
Before you can build WebSVF, you must install and configure the following dependencies on your local machine. 
## **Installing Dependencies**
- Git
- [Node.JS](https://nodejs.org/en/download/)
- Yarn 
    - Install on [Ubuntu](https://classic.yarnpkg.com/en/docs/install/#debian-stable)
    - Install on MacOS: `brew install yarn`
    - Download on [Windows](https://classic.yarnpkg.com/en/docs/install/#windows-stable) 
- [VSCode](https://code.visualstudio.com/)
- Docker
    - Install on [Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
    - Install on [MacOS](https://hub.docker.com/editions/community/docker-ce-desktop-mac/)
    - Install on [Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows/)
- Clone of the [WebSVF repo](https://github.com/SVF-tools/WebSVF) on your local machine

## **Building WebSVF Extension** ##
To build WebSVF, you need to clone the source code repository and use VS Code Extension Manager to install the SVFTOOLS
```
# Clone from WebSVF repo
git clone https://github.com/SVF-tools/WebSVF --depth 1 

# Go to SVFTOOLS directory 
cd ./WebSVF/src/SVFTOOLS

# Install dependencies
yarn

# Install the Visual Studio Code Extension Manager
npm install -g vsce 

# Generate a .vsix file
vsce package 
```

## Enable the SVFTOOLS extension 
This building process will output a **svftools-[version].vsix** file, which could be used to generate the extension. 
1. Click on the Extensions icon in the Activity Bar on the side of VS Code 
2. Click more to install extension from the generated .vsix file
<img src='https://github.com/SVF-tools/WebSVF/blob/master/docs/vsix_install.png?raw=true' width='720'/>

