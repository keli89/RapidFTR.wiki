## If you have not yet created username/password for CouchDB:

* Either run:
`bundle exec rake db:create_couch_sysadmin[<desired-username>, <desired-password>]`

* Or go to: `localhost:5984/_utils` (assuming that's where your CouchDB is running)
  * Click on "Signup" at the bottom right
  * And choose what username and password you want to use

## Once you have a username/password for CouchDB:

* Run:
`bundle exec rake db:create_couchdb_yml[<username>, <password>]`

That will create the CouchDB configuration file at `config/couchdb.yml`

## Seeding the Database

* Run:
`bundle exec rake app:reset`
This will add all the seed data (users and form sections)

## First run:

* Run:
`bundle exec rake app:run`
This will compile the assets, start Solr and start a Scheduler job in the background

* You can also run these individually:
```
bundle exec rake sunspot:clean_start
bundle exec rake scheduler:restart
rails server
```

Most of the time, you won't need the Scheduler (unless you're doing some work on the Scheduler). So its enough if you just start Solr, and henceforth just use `rails server` normally as in any rails project.
