Before we proceed by creating the node js application, we need to install the following
npm
node
Open command prompt and check the versions by giving the commands as shown below




Now create a free account in Heroku and verify the user. You can create your account at www.heroku.com. Then confirm the user to proceed.
Then download the heroku CLI version from https://devcenter.heroku.com/articles/heroku-cli#download-and-install After installation you can check the version as shown in the image below



Now the initial setup is ready and we can proceed with the next step.

Procedure :
Create a node js application with any webservice. In this case I have used google charts shown in the code snippet below



For the pie charts, we retrieve the data from the document created in mongo DB



Go to the project repository in command prompt and add heroku dependency to it as shown in the below image



Now login to your heroku account from the command prompt



Once the app is created we can test in the local host as shown in the below image



We can check the application at http://localhost:5000



After testing we need to push the code to the remote repository to deploy on to heroku cloud platform

First initialize git and add the files to git staging

Now commit the code and push to remote repository

Then create the app in heroku using "heroku create"

The above steps are covered in the below image





Now our application is deployed on the heroku cloud platform and can be accessed in the given URL shown when the "heroku create" is run.

We can also check the deployed application in heroku dashboard as shown below



My application deployed on heroku can be accessed at https://obscure-sierra-41123.herokuapp.com/

output



References
https://devcenter.heroku.com/articles/heroku-cli#getting-started
https://devcenter.heroku.com/articles/heroku-cli#windows