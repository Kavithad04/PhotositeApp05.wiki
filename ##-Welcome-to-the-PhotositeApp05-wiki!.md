## Project Description:
This is a mini project that explains how to create a simple Photo-site rails application using SQLite and deploy the project in AWS EC2 instance. Here, I approached two ways when deploying it on the cloud. First, I created a Docker container in my local machine and deploy them in AWS EC2 instance and the other one is deploying the Rails application straight away in the EC2 instance. 

## Prerequisites: Install Ruby, Rails, IDE(Rubymine IDE), Github, Docker, and AWS Console account

**Table of contents:**
1. Create simple Photo-site rails application on RubymineIDE
2. Creating Docker image, DockerContainer and deploying in AWS EC2 instance
3. Launching AWS EC2 instance
4. Deploying Rails Application on EC2 Instance
5. Issue 1 - "what happens when an instance stops running?"
6. Issue 2 - "what happens when you reboot an instance and what can you do?"

**How to create a simple rails application:**

_Youtube link - _ [here](https://www.youtube.com/watch?v=m17wHscMi2Q)

1. Database: The first step, I approached is to create a Database table for User, Comments, and Photos. In this application I used SQLite
    1. Models: To create a model for Users, Comments, and photos - Tools/Run Rails generator/models and I gave the model name. There I have established the relationships for each model. For example, User can have many comments and many phots, Photos should belong to one user and it can have many comments, and comments should belong to one user and one photo 
    2. Migration: When I created models, the Migration file will be created under DB/migrate folder. In this file, I created a column for the tables user, photos, and comments
    3. Data: Since, this is a simple and basic photo site application, All the user data, comments, and photo information will pre-populated and that can be uploaded in one file under db/migrate folder. This file will have the respective information for all the columns we created just like how we use the insert query in a traditional database
    4. Controller and views: In this section, I have created two-controller User and comments which implement the URL  

**Creating Docker image, DockerContainer and deploying in AWS EC2 instance**

1. I Create a Docker File in RubyMine

<img width="644" alt="Image (19)" src="https://user-images.githubusercontent.com/71798208/94748191-9b626900-0335-11eb-8390-a83aa6a7e50c.png">

2. In Edit the configuration page, I gave the required changes to build the image. Image name, then I clicked build image option to run the image in a container after building and bound the host and container ports

<img width="320" alt="Image (22)" src="https://user-images.githubusercontent.com/71798208/94748714-c8634b80-0336-11eb-8248-33d182035960.png">

3. Run the Docker file by clicking run at the top right 

<img width="594" alt="Image (20)" src="https://user-images.githubusercontent.com/71798208/94748195-9d2c2c80-0335-11eb-9a5c-d6282e690ac0.png">

4. Now, The RubyMine built the Docker image and running it in the container successfully

<img width="1280" alt="Image (23)" src="https://user-images.githubusercontent.com/71798208/94748843-26902e80-0337-11eb-843f-343da87a7d48.png">

<img width="795" alt="Image (25)" src="https://user-images.githubusercontent.com/71798208/94749963-e41c2100-0339-11eb-986f-5633922100fa.png">

**Launching AWS Ec2 instance:**

1. I clicked Launch Instance in Amazon Ec2 instance dashboard
<img width="637" alt="Image (5)" src="https://user-images.githubusercontent.com/71798208/94745174-11170680-032f-11eb-9786-ff0b89ca6abf.png">

2. Choose an Amazon Machine (AMI) and I selected Ubuntu Server 20
<img width="817" alt="Image (6)" src="https://user-images.githubusercontent.com/71798208/94745505-add9a400-032f-11eb-997b-c2038e216be6.png">

3. Choose an Instance type as t2.micro

<img width="739" alt="Image (7)" src="https://user-images.githubusercontent.com/71798208/94745639-f2653f80-032f-11eb-8480-a3b40eedc15f.png">

4. On the Review Launch page, Choose Launch

<img width="792" alt="Image (12)" src="https://user-images.githubusercontent.com/71798208/94746445-91d70200-0331-11eb-933b-cf7fccf28296.png">

5. Select an existing key pair or create a new key pair page, I downloaded a new pair and saved it on my local machine. And, Clicked Launch Instance

<img width="387" alt="Image (13)" src="https://user-images.githubusercontent.com/71798208/94746448-93a0c580-0331-11eb-9265-ecb4624c45df.png">

The instance will be created successfully with status as running

<img width="718" alt="Image (14)" src="https://user-images.githubusercontent.com/71798208/94746450-94d1f280-0331-11eb-84d6-f98afa3288d0.png">

<img width="736" alt="Image (15)" src="https://user-images.githubusercontent.com/71798208/94746452-96031f80-0331-11eb-9a58-628ef7f6c759.png">

To connect to that instance I performed the following steps

<img width="482" alt="Image (16)" src="https://user-images.githubusercontent.com/71798208/94746457-97cce300-0331-11eb-9cdb-972fd06cfa8e.png">

**- Deploying Docker in AWS EC2 Ubuntu 20.04** link: 

1. Connect to instance: ssh -i "aws_mykey.pem" ubuntu@ec2-34-221-45-97.us-west-2.compute.amazonaws.com

2. Install Docker in ubuntu - I followed this page [How To Install and Use Docker on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

3. Push Docker image from Ruby mine to Docker hub 

<img width="770" alt="Image (31)" src="https://user-images.githubusercontent.com/71798208/94785238-2e29f480-0384-11eb-96b4-c5097e455a9f.png">

4. Pull Docker image to Ec2 instance using this command "sudo docker pull kavitha0d4/photositeapp:photositeapp"

5. Check your images has been pulled by "Docker image"

6. Finally run the docker container "sudo docker run -p 3000:3000 850236cd2c08"

http://34.221.45.97:3000/user/index

<img width="504" alt="Image (34)" src="https://user-images.githubusercontent.com/71798208/94786790-4a2e9580-0386-11eb-8f1f-e8ec25ffdd8d.png">

<img width="634" alt="Image (35)" src="https://user-images.githubusercontent.com/71798208/94786802-4d298600-0386-11eb-8c8f-a1931307f33f.png">

**- Deploying Rails application in Ubuntu** link: 

I created another EC2 instance and deployed rails application using the below steps. link [here](https://www.youtube.com/watch?v=6t0x8HkwGL0)



**Instance Summary:**
<img width="766" alt="Image (27)" src="https://user-images.githubusercontent.com/71798208/94750666-6d802300-033b-11eb-8135-ddf12c29df00.png">

1. Connect to SSh using the following commands
      "ssh -i /Users/kavitha/Downloads/mykeypair.pem ubuntu@18.237.165.119"

2. Install ruby 
      "sudo apt install ruby-railties"

3. Install rubygems
      "sudo apt=get install rubygems"
      
4. Install rails
      "sudo gem install rails"
  
5. Install yarn 
      "curl -o- -L https://yarnpkg.com/install.sh | bash"

6. Install nodejs
      "curl -fsSL https://deb.nodesource.com/gpgkey/nodesource.gpg.key | apt-key add -;"

7. Install SQLite
      "sudo apt-get update -qq && apt-get install -y sqlite3 libsqlite3-dev"

7. Install Bundle
      "bundle install"

8. I Copied the project folder Photosite005 from the local machine to Ubuntu - Virtual machine by using the following command**
      "scp -i /Users/kavitha/Downloads/mykeypair.pem -r Photosite05 ubuntu@18.237.165.119:/home/ubuntu"

Finally, I set the security group in your AWS console, so the port 3000 should be accepted, and run the rails application on Ubuntu using "rails s -b 0.0.0.0"

<img width="352" alt="Image (29)" src="https://user-images.githubusercontent.com/71798208/94756037-40d40780-034b-11eb-956b-105e71d3145e.png">

**Issue 1 - "what happens when an instance stops running?"**
When the instance stops, the Virtual machine connection will be lost permanently. Usually, Amazon will not charge after stopping the Instance but will be charging for storage volume because the data on the EBS volume will remain.



**Issue 2 - "what happens when you reboot an instance and what can you do?"**
When rebooting the instance, it holds its Private address but the Public IP address changes because it is not static. Rebooting does not cost anything, billing starts when the user starts the instance and stops when terminating.

So, We need to assign IP in Elastic IP and then need to associate that newly assigned IP to the instance, So now if we reboot the server also IP will not change.



