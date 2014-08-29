The most recent local database can be downloaded here: http://s3.StaticVoidGames.com/local/StaticVoidGamesDerbyDB_201408291657.zip

That zip file contains a single directory: StaticVoidGamesDerbyDB. This directory is a [Derby](http://db.apache.org/derby/) database containing a localized version of the Static Void Games database that can be used to run Static Void Games locally.

Unzip that directory anywhere you want. 

Then edit the local.properties file in your Static Void Games source code so the database.location property is set to "jdbc:derby:path/to/StaticVoidGamesDerbyDB" (without the quotes).

Note that this database has been stripped of users who have opted out of being included in the local database, as well as any unpublished games. Email addresses have been stripped out, and the password hash is set to the bcrypt hash of "password" (again, without the quotes).