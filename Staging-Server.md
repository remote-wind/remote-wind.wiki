Staging is intended as middle stage between between development and production. It´s perfect for showing ideas to other developers or stake-holders which may not yet be ready for production.

The staging instance is available on Heroku.
[http://www.remote-wind-staging.herokuapp.com](http://www.remote-wind-staging.herokuapp.com)
`git@heroku.com:remote-wind-staging.git`

Not that after adding a second Heroku remote you need to specify `--app remote-wind` when using the CLI (or `--app remote-wind-staging`). 

## How-to:
### Add staging as a GIT remote
`git remote add staging git@heroku.com:remote-wind-staging.git`
### Push a topical branch to staging master
If you want to try out a feature in staging which is in a topical branch you need to overwrite the master of the staging server. 
`git push staging my-topical-branch:master -f`
NB! Be very careful when using push with  the `-f` flag!
### Copy the DB from production to the staging enviroment.
1. Create a new capture:
```SSH
heroku pgbackups:capture --app remote-wind
```
2. Restore the staging DB from the capture:
```SSH
heroku pgbackups:restore DATABASE `heroku pgbackups:url --app remote-wind` --app remote-wind-staging
```

