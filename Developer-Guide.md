### In this page:
* [Prerequisites](#Prerequisites)
* [Setting up WebSVF on AWS for Multi-User](#Setting-up-WebSVF-on-AWS-for-Multi-User)
  * [Setup Task Definition](#Setup-Task-Definition)
  * [Create Cluster](#Create-Cluster)
  * [Check Launch Template](#Check-Launch-Template)

## **Prerequisites**
1. **Git**
2. **[Node.JS](https://nodejs.org/en/download/)**
3. **Yarn** 
	- Install on [Ubuntu](https://classic.yarnpkg.com/en/docs/install/#debian-stable)
	- Install on MacOS: `brew install yarn`
	- Download on [Windows](https://classic.yarnpkg.com/en/docs/install/#windows-stable) 
4. **[VSCode](https://code.visualstudio.com/)** OR **[Code-Server](https://github.com/cdr/code-server)**
5. **Docker**
    - Install on [Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
    - Install on [MacOS](https://hub.docker.com/editions/community/docker-ce-desktop-mac/)
    - Install on [Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows/)
6. **Clone of the [WebSVF repo](https://github.com/SVF-tools/WebSVF) on your local machine**

## **Setting up WebSVF on AWS for Multi-User**

We recommend to use Elastic Container Service (ECS), if you require multiple user to have their own instances of WebSVF running. 

ECS enable developers to make their application highly scalable, fast, and easy to manage using containers. Detailed information about ECS can be found [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)

Tasks within ECS are handled using [AWS SDK for Javascript](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/) which are created programatically during user signup. 

<br />

To Setup WebSVF on AWS ECS, you can follow the below steps:

### Setup Task Definition

> Task Definition is where you will configure your container. You will be able to select the docker image, CPU and memory allocation, launch type, IAM roles etc.

Once you are in your Elastic Container Service page on AWS, click Task Definitions and then click **"Create Task Definition"**. 

After you have chosen to "create a new task definition", you will be prompted to select between EC2 and Fargate. **Select EC2**.

It will then finally take you to a page where you can configure your container. For WebSVF, you can replicate the below information on each field:

* **Task Definition Name:** Name of your choice
* **Requires Compatibilities:** EC2
* **Task Role:** Leave Blank i.e None
* **Network Mode:** default
* **Task Execution Role:** Create New Role
* **Task Memory:** 2024 (or more)
* **Task CPU:** 1024 (or more)

Also add the container by clicking on "Add Container". This is where you specify what container you will be running.

* **Container Name:** Name of your choice
* **Image:** winoooops/websvf-docker
* **Container Port:** 8080

> Everything else for Task Definitions can have the default value

Then, click on "Create".

<br />


### Create Cluster

> Cluster is basically just a group of tasks or services. More about clusters can be found [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html)

To create a cluster, click on "Clusters" and then click on "Create Clusters". 

You enter the values below for each fields:

* **Select Cluster Template**
  * EC2 Linux + Networking

* **Configure Cluster**
  * **Cluster Name:** Name of your Choice
  * **EC2 Instance Type**: t2.medium i.e. minimum requirement is 4GB memory and 2 vCPU
  * **Keypair**: Select an existing keypair (if any) or create a new one. **Do not leave as "None"**
  * **VPC:** Select VPC (if any) or create a new one
  * **Subnets:** Add all subnets from the dropdown
  * **Security Group:** Create a new Security Group
    * Security Group needs to have all the TCP ports allowed from Anywhere (0.0.0.0/0)
  * **Container Instance IAM Role: Create new role

> Everything else for Clusters can be left as default

Click on "Create"


<br />

### Check Launch Template

After your Task Definition and Cluster have been setup, you will need to configure the Launch Template for EC2 Instances that our containers will be running on. 

Launch Templates are necessary in order to auto-scale our EC2 instances where are containers will be running. 

Without Launch Instances, you will need to select the EC2 parameters every time you create a new EC2 Instance. More information about Launch Instances can be found [here](https://docs.aws.amazon.com/autoscaling/ec2/userguide/LaunchTemplates.html)

To configure Launch Template, you will need to go the EC2 page, click on Launch Template and follow the below steps:

* Find the Launch Template that was created was ECS service associated with the cluster you created for WebSVF. It usually named as "EC2ConatinerService-\<clustername\>-......"
* Click on the Launch Template and ensure the configuration is correct. Check the "Instance type" and ensure t2.medium (or more) is selected.
* Optional: Test the Launch Template by create a new EC2 instance using this Launch template on AWS console.

That's it! AWS configuration set up is done. Everything else such as creating tasks upon new user signup, create new Instances to scale up our application is done using [AWS SDK for Javascript](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/).

<br />


### **Next Steps:**
* Clone the repository
* Navigate to "src/landing-page" and Remove "homepage" from package.json to run it on local host
* run `yarn install` to install all packages
* run `yarn start` to run app on localhost