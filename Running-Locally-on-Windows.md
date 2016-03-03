# Setup SVG Locally for Windows

### Step 1: Install Maven
- Download Maven (Binary ZIP) from [Apache's website](http://maven.apache.org/download.cgi).
- Extract the Maven folder to where ever you desire, just note its location.
- Open Windows Environment Variables: Control Panel > System and Security > System > System Properties (aka Advanced system settings) > Advanced Tab > Environment Variables.
- Create 3 new System Variables:
 - JAVA_HOME - Point it to your JDK location.
 - M2_HOME - Point it to the maven directory you created earlier.
 - M2 - Point it to `%M2_HOME%\bin`.
- Create or append the Path variable with `%M2_HOME%\bin;%JAVA_HOME%\bin;`.  
 - *To test if it works, open the command prompt (cmd.exe) and type `mvn -version`.*  

### Step 2: Install Tomcat
- Download Tomcat7 (Core ZIP) from [Apache's website](http://tomcat.apache.org/download-70.cgi)
- Extract Tomcat to where ever you desire; its files will be used to turn on/off the tomcat service.
- Open the command prompt (cmd.exe) and type `cd /path/to/extracted/tomcat/folder/bin`.
- Run command `service.bat install`
- Now you can use the `start.bat` and `stop.bat` to start/stop the server.

### Step 3: Download the local database
Go to [this page](https://github.com/KevinWorkman/StaticVoidGames/wiki/Local-Database) for instructions.

### Step 3.5 (OPTIONAL): Download the S3 zip and upload it to your own S3 account.
You only need to do this if you'll be interacting with uploads (new games, images, etc). This requires an AWS account. Go to [this page](https://github.com/KevinWorkman/StaticVoidGames/wiki/Local-S3) for instructions.

### Step 4: Download the code from GitHub

### Step 5: Build the code
Setting up eclipse: link to Tomcat, run mvn eclipse:eclipse
You can either use an IDE of your choice, or build using maven from the command line.

### Step 6: Put it all together
Copy the StaticVoidGames .war file into your Tomcat applications directory and start Tomcat. Navigate to wherever you put it, and you should see Static Void Games running locally!
Note that anything you submit (comments, etc) will **not** be reflected in the live site.

### Step 7: Make some changes

### Step 8: Rebuild, see your changes

### Step 9: Commit your changes