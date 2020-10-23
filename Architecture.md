## Architecture Diagram 
<img src='https://github.com/SVF-tools/WebSVF/blob/master/docs/Architecture.png?raw=true' width='720'/>

The above architecture diagram shows the key components of WebSVF including the landing page, AWS services and the Docker image

## Landing Page
The landing page which is hosted in GitHub pages is where end users can login to view their code-spaces with prebuilt SVF environment. The landing pages consists of 3 main pages : Login/Signup, About and Dashboard

Landing page not only handles the view of the website but also communicates with the firebase to store user data and authenticate users (login and signup). It also consists of code to interact with AWS services using AWS SDK. So every time a user registers, certain AWS functions get fired that communicates with AWS cloud to prepare a code-space for users with SVF tools/extensions pre-installed.

## Elastic Container Service

## Docker (Docker Hub and Docker Image)

## VS Code Extensions