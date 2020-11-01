# Recommendations for the Jila Backend Application

Overall the simplistic nature of this backend application is fairly solid. The trend of these apps being created and deployed may not necessarily lean towards having any developers on active support or development of this project. Generally only on the build. So we want to reduce the amount of custom code as possible. [Activeadmin](https://activeadmin.info/) is a good solution for this use case.

This code specifically for the Gooniyani language was forked from the [Jila Framework](https://github.com/JilaFramework) open source repositories. All changes suggested here should be **first** applied to the upstream Jila repositories then merged back into here.

We have created a [tech debt backlog](https://github.com/yiyili-community/gooniyandi-backend/projects/1) to go through. Remember that these need to be addressed UPSTREAM to the Jila Framework repo. 

The only real recommendation here is to bring up all the dependencies up to date. This is including but not limited to..
1. Ruby Interpreter at least 2.5+ (ideally whatever is the latest version)
This will be useful because currently 2.1 is the version and is EOL (End of Life) going to the latest version will buy lots of time.

2. Ruby on Rails v6 +
There are many improvements both performance and functionality with Rails 6. If you cannot get to Rails 6+, 5.2+ would be great. this is important as the library the backend uses for uploading to s3 is called [paperclip](https://github.com/thoughtbot/paperclip) is deprecated for a [ActiveStorage](https://guides.rubyonrails.org/active_storage_overview.html)

3. Activeadmin 2.8.1 or latest
4. Create a CI build - via CircleCI or another free online CI tool. Ensure there is a Daily build job as this code may not be developed against for long periods of time and knowing the build is broken asap is really helpful.

5. Document the API preferably in the README or in a separate markdown file eg `docs/api.md`
This is important as upgrading the libraries and ruby versions have seem to effected the json parsing or serialisation in the app (more info below). There is a recommendation to build a new mobile app in react native so knowing the API and its response data is super important here.

6. Update the rest of the dependencies .. ie `bundle update`

7. Create a runbook on how to deploy to Heroku or add a script with the commands to deploy to Heroku. Using Heroku is fairly simple and should be the preferred option for the backend.

## Note Regarding Upgrading
There is a PR which is a WIP https://github.com/JilaFramework/jila-backend/pull/9
This needs some test fixing as the serialisation of the API data has changed. This would break our app which is why we have left it for now. But this should get you part way there.

When upgrading Rails and Ruby please do NOT upgrade everything all at once. Sometimes you may need to upgrade a few things together but try to focus on bumping 1 thing at a time.
There is some advice on [Upgrading Rails Versions](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html) so have a read of that.

### How much time should this take?
Well as always it depends right.. As long as things are straight forward it shouldn't take more than a few days at most a week for a dev pair to upgrade / test / document / set up Ci and dependabot auto upgrades. Remember you don't have to go to all the latest versions if you're stuck in a rabbit hole.. Use common sense.

## Data pipeline recommendation
1. It is recommended to re-engineer seeds.rb (the data population script) to make it cleaner and easier to maintain. Ideally, there should be a rake task to take a .csv file and does the database import (which should take care of all database handlings). Seeds.rb should only concern about the data transformation logic (from Lexique to .csv format). 

It will result in cleaner separation of concerns, and support better debugging and inspectiing of data. 

## Other data recommendations
We suggest how a "similar" words functionality may work. We can quite feasibly use Natural Language Processing (such as Word2Vec, or word embeddings) to determine which other words are similar to a given word. From then, we can engineer the database and frontend/backend to add extra columns to support the "Find similar word" feature. 