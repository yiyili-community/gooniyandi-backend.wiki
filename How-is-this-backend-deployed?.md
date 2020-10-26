# Where is the Application Hosted?

The backend where the admin UI and API exist are hosted in Heroku. https://gooniyandi-backend.herokuapp.com/admin 
This is because Heroku has a free tier which should be sufficient for the level of usage that this app requires. 

Currently there is an admin account tied to the `gooniyandiapp@gmail.com` email address.

Whenever there is a change merged into the main branch (master) there is a [Circle CI](https://app.circleci.com/pipelines/github/yiyili-community/gooniyandi-backend?branch=master) job that will run to create a new docker container, push it to Heroku then deploy it as the new running container. Note: if there are any database migrations it will also run them automatically on every deploy.