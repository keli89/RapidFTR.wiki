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

## Initial setup and seeding the database

* Run:
`bundle exec rake app:reset`
This will add all the seed data (users and form sections)
