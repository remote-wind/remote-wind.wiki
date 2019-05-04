Create a new empty db
```
createdb -T template0 remote_wind_live_db
```
Populate it with correct structure:
```
rake db:migrate
```
Create a backup on heroku
```
heroku pg:backups:capture --app remote-wind
```
Download
```
curl -o latest.dump `heroku pg:backups:url --app remote-wind`
```
Rebuild with data from heroku
```
pg_restore --verbose  --no-acl --no-owner --host=localhost -O --dbname=remote_wind_live_db latest.dump
```
To re-create LatestObservations from Observations
```
Observation.select('DISTINCT ON ("station_id") *').order(:station_id, created_at: :desc, id: :desc).each {|o| LatestObservation.create o.attributes.except :id}
```