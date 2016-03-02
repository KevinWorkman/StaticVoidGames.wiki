Versions of the local database can be downloaded from here: http://s3.staticvoidgames.com/local/index.html

Download the newest one (it's at the top).

That zip file contains a single directory: StaticVoidGamesDerbyDB. This directory is a [Derby](http://db.apache.org/derby/) database containing a localized version of the Static Void Games database that can be used to run Static Void Games locally.

Unzip that directory anywhere you want. 

Then edit the local.properties file in your Static Void Games source code so the database.location property is set to "jdbc:derby:path/to/StaticVoidGamesDerbyDB" (without the quotes).

Note that this database has been stripped of email addresses, and the password hash is set to the bcrypt hash of "password" (again, without the quotes).