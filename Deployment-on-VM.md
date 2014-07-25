# Deployment

To deploy the HPI Career Portal in production mode under [https://www.hpi.uni-potsdam.de/connect/jobportal/](https://www.hpi.uni-potsdam.de/connect/jobportal/) we use Capistrano 3. To serve the site an nginx-unicorn webserver combination is used. Since the inital setup of the deployment procedure is already done, for new users to be able to deploy only a few steps are necessary:

### 1. Get a user on the VM

To get a user ask the Admins or possibly one of the people already having a user with admin rights on the VM.

### 2. Obtain the necessary access rights

For a user to be able to deploy so everything works and has the necessary rights, he has to be added to the group deployers:

`usermod -a -G deployers [username]`

Also he should have sudo rights to be able to start/restart the nginx server.

### 3. Create your own deploy.rb

Because everybody should deploy with its own user, the deploy.example.rb in the config directory has to be copied to deploy.rb and the username filled out in line 6.

### 4. Deploy

To deploy now just execute `cap production deploy` in the rails directory.


All tasks executed during deployment are provided by gems directly or in the lib/capistrano/tasks directory. For more information check out the github page of the [capistrano gem](https://github.com/capistrano/capistrano).
