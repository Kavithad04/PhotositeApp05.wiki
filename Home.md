## Welcome to the PhotositeApp05 wiki!

**Project Description:** 
In this section, we are going to see how to create a simple photosite app rails application using SQLite and deploy the project in AWS EC2 instance. Here, I approached two ways when deploying. First, created Docker container in my local machine and deploy them in AWS EC2 and other one is deploying Rails application staright away in EC2 instance. 

**Prerequisites:** Install Ruby, Rails, and IDE(Rubymine IDE)

**Table of contents:**
1. How to create simple photosite rails application on RubymineIDE
2. How to create Dockerimage and DockerContainer
3. Creating AWS EC2 Instance
4. Deplyoing Docker Container 
5. 


**How to create simple rails application:**

Youtube link to this section: 

In this section, I created three models using Tools/Run rails generator/model - User, Photo and comment, successful completion will create a respective migration file under apps/models/user.rb 





 




**How to push the code to GitHub from Rubymine IDE**
1. Open a Command prompt
2. cd/ /Users/kavitha/RubymineProjects/Photosite05
3. git init
4. git add .
5. git status
4. git commit -m "First commit"
5. git remote add origin https://github.com/Kavithad04/PhotositeApp05.git
6. git push -u origin master
7. Give Github username and password
Your code will be pushed to Github repository..!!!


Section 4:
How to Deploy Rails application on AWS EC2 instance

1. Create an AWS EC2 instance
2. EC2
3. Launch Instance
4. Connect to SSh using the following commands
ssh -i /Users/kavitha/Downloads/mykeypair.pem ubuntu@18.237.165.119
Install ruby
Install rails
Install yarn "curl -o- -L https://yarnpkg.com/install.sh | bash"

**Copy the project folder from local machine to Virtual machine by using following command**
  scp -i /Users/kavitha/Downloads/mykeypair.pem -r Photosite05 ubuntu@18.237.165.119:/home/ubuntu


Go to the directory when application stored and then run the below command

/Photosite05$ rails s -b 0.0.0.0:3000





