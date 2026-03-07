# Administration and Maintenance

## Creating Backups
http://kuroigamen.com/31

If you are hosting Lokka on Heroku, you can download your data locally as follows:

    $ sudo gem install taps
    $ heroku db:pull sqlite://backup.sqlite3

Follow the on-screen instructions.

## Uploading Data to Heroku

If you are hosting Lokka on Heroku, you can upload your local data to Heroku as follows:

    $ sudo gem install taps
    $ heroku db:push sqlite://backup.sqlite3

Follow the on-screen instructions.

## Upgrading to the Latest Version
* Note: Pre-upgrade Precautions

## Migrating Lokka
