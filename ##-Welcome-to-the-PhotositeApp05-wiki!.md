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


2. Choose an Amazon Machine (AMI) and I selected Ubuntu Server 20


3. Choose an Instance type as t2.micro


4. On the Review Launch page, Choose Launch


5. Select an existing key pair or create a new key pair page, I dowloaded a new pair and saved on my local machine. And, Clicked launch Instance

Instance will be created successfully with status as running. To connect to that instance I performed following steps


<img width="1135" alt="Image (4)" src="https://user-images.githubusercontent.com/71798208/94744317-98637a80-032d-11eb-8f50-7cb9c300d1d4.png">
<img width="1280" alt="Image (4) copy" src="https://user-images.githubusercontent.com/71798208/94744327-9bf70180-032d-11eb-9f8c-8f0e5222c756.png">
