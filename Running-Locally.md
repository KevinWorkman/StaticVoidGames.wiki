# Setup for Running Static Void Games Locally

### Step 1: Install Maven
You need this to build the code.

### Step 2: Download Tomcat
This will turn your computer into a server.

### Step 3: Download the local database
Go to [this page](https://github.com/KevinWorkman/StaticVoidGames/wiki/Local-Database) for instructions.

### Step 3.5 (OPTIONAL): Download the S3 zip and upload it to your own S3 account.
You only need to do this if you'll be interacting with uploads (new games, images, etc). This requires an AWS account. I still have to put this together.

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