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
<img width="817" alt="Image (6)" src="https://user-images.githubusercontent.com/71798208/94745505-add9a400-032f-11eb-997b-c2038e216be6.png">

3. Choose an Instance type as t2.micro
<img width="739" alt="Image (7)" src="https://user-images.githubusercontent.com/71798208/94745639-f2653f80-032f-11eb-8480-a3b40eedc15f.png">

4. On the Review Launch page, Choose Launch
<img width="792" alt="Image (12)" src="https://user-images.githubusercontent.com/71798208/94746445-91d70200-0331-11eb-933b-cf7fccf28296.png">

5. Select an existing key pair or create a new key pair page, I downloaded a new pair and saved on my local machine. And, Clicked Launch Instance
<img width="387" alt="Image (13)" src="https://user-images.githubusercontent.com/71798208/94746448-93a0c580-0331-11eb-9265-ecb4624c45df.png">

The instance will be created successfully with status as running. 
<img width="718" alt="Image (14)" src="https://user-images.githubusercontent.com/71798208/94746450-94d1f280-0331-11eb-84d6-f98afa3288d0.png">

<img width="736" alt="Image (15)" src="https://user-images.githubusercontent.com/71798208/94746452-96031f80-0331-11eb-9a58-628ef7f6c759.png">

To connect to that instance I performed the following steps
<img width="482" alt="Image (16)" src="https://user-images.githubusercontent.com/71798208/94746457-97cce300-0331-11eb-9cdb-972fd06cfa8e.png">
