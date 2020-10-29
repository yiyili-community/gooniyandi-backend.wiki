# Heroku
Gooniyandi-backend runs on the Heroku free dyno, which sleeps after 30 mins of inactivity, otherwise always on depending on your remaining monthly free dyno hours. For more details, see: https://www.heroku.com/pricing

The Heroku app has 2 add-ons: Postgres and Bucketeer. The Hobby Dev Postgres instance has 1GB of storage, while the Hobby Bucketeer instance has 5GB.

The total cost associated with Heroku is:

| Service             | Cost         |
|---------------------|--------------|
| Heroku (free tier)  | $0           |
| Postgres (Hobby Dev)| $0           |
| Bucketeer (Hobby)   | $5/month     |
| **Total**           | **$5/month** |

## Bucketeer
To upgrade the Bucketeer instance, go the `Resources` page, click on the button on the very right of the Bucketeer row, then select `Modify Plan`.

![heroku resources 1](img/heroku-1.png)


![heroku resources 2](img/heroku-2.png)
