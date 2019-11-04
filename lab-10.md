#              Advance Software Engineering, Course 5551 Lab Assignment 10
                                      
> ### NagaBabu Chilkuri(class id = 4) 


## Introduction :

### Objectives:

* **Deploy your Lab Exercise -9 to Heroku**
* **Mention all the steps in report.**
* **Provide your deployed application link in wiki.**

### Implementation:

### STEP-1:

First, we need to create a Heroku account and login into the account with your credentials and create new app to deploy your project.

![](https://github.com/Nagu34/lab-9/blob/master/1.PNG)

### STEP-2:

Follow the below steps in CLI to login to your heroku account and deploy the project.
Install the Heroku CLI
Download and install the Heroku CLI.

If you haven't already, log in to your Heroku account and follow the prompts to create a new SSH public key.

$ heroku login

Clone the repository

Use Git to clone new-app-started's source code to your local machine.

`$ heroku git:clone -a new-app-started`

`$ cd new-app-started`

Deploy your changes

Make some changes to the code you just cloned and deploy them to Heroku using Git.

`$ git add .`

`$ git commit -am "make it better"`

`$ git push heroku master`

### OUTPUT:

![](https://github.com/Nagu34/lab-9/blob/master/Screen%20Shot%202019-11-03%20at%206.32.56%20PM.png)

>The output of the registration page.
 
 ![](https://github.com/Nagu34/lab-9/blob/master/Screen%20Shot%202019-11-03%20at%206.33.18%20PM.png)

>Output of the login page.
 ![](https://github.com/Nagu34/lab-9/blob/master/Screen%20Shot%202019-11-03%20at%206.35.36%20PM.png)
 
### Heroku link:

https://new-app-started.herokuapp.com/register


