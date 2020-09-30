**Project Description:** 
In this section, I am going to show how to create a simple Photo-site app rails application using SQLite and deploy the project in AWS EC2 instance. Here, I approached two ways when deploying it on cloud. First, I created a Docker container in my local machine and deploy them in AWS EC2 instance and the other one is deploying the Rails application straight away in the EC2 instance. 

**Prerequisites:** Install Ruby, Rails, IDE(Rubymine IDE), Github, Docker and AWS Console account

**Table of contents:**
1. Create simple Photo-site rails application on RubymineIDE
2. Launching AWS EC2 instance
3. Creating Docker image , DockerContainer and deploying in AWS EC2 instance
4. Deploying Rails Application on EC2 Instance
5. Issue 1 - what happens when an instance stops running?"
6. Issue 2 - "what happens when you reboot an instance and what can you do?"

**How to create a simple rails application:**

Youtube link - 

1. Database: First step, I approached is to create a Database table for User, Comments and Photos. In this application I used SQLite
    1. Models: To create a model for User, Comments and photos - Tools/Run Rails generator/models and I gave the model name. There I have established the relationships for each model. For example: User can have many comments and many phots, Photos should belong to one user 
    2. Migration: When I created models, Migration file will be created under db/migration folder. In this file I created column for the tables user, phots and comments
    3. Data: Since, this is a simple and basic photo site application, All the user data, comments and photo information will pre populated and that can be Inserted in one file under db/migration folder. This file will have the respective informations for all the columns we created just like how we use insert query.
2. Controller and views: This section will be used123

Launching AWS Ec2 instance:

 Youtube link -

1. I clicked Launch Instance in Amazon Ec2 instance dashboard
<img width="637" alt="Image (5)" src="https://user-images.githubusercontent.com/71798208/94745174-11170680-032f-11eb-9786-ff0b89ca6abf.png">

2. Choose an Amazon Machine (AMI) and I selected Ubuntu Server 20

3. Choose an Instance type as t2.micro


4. On the Review Launch page, Choose Launch


5. Select an existing key pair or create a new key pair page, I downloaded a new pair and saved on my local machine. And, Clicked Launch Instance

The instance will be created successfully with status as running. To connect to that instance I performed the following steps

