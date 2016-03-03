Eclipse is an IDE (integrated development environment), which is an editor designed for code that comes with a set of tools that make working with code easier. You could edit code in a basic text editor and compile via the command line (and in fact, I recommend that novices do exactly that on their first few projects), but for bigger projects like a web application, an IDE is a pretty critical tool.

You can use any IDE to modify the code, but Eclipse is what I use, so I figured I'd put together a little guide on how to setup Static Void Games in Eclipse.

### Step 1: Download Maven
* Go to the [Maven Downloads](http://maven.apache.org/download.cgi) site and download Maven.
* Unzip the Maven directory wherever you want.
* Add the Maven/bin location to your PATH system variable.
** This will allow you to use Maven from the command line, which we'll need to do later.
** The way you do this depends on which system you're on.

### Step 2: Install Tomcat
* Go to the [Tomcat 8.0 Download page](http://tomcat.apache.org/download-80.cgi) and download the latest Tomcat zip.
* Unzip that directory wherever you want.

### Step 3: Download the source
* Go to the [repository homepage](https://github.com/KevinWorkman/StaticVoidGames) and either clone or fork the repository. This will give you a copy of the source code in your own GitHub repository.
* You can also just download the zip, and unzip it to whatever directory you want.

### Step 4: Download the local database
* Go to the [local database](http://s3.staticvoidgames.com/local/index.html) page and download the local database zip file.
* The zip contains a single directory. Unzip the directory wherever you want.

### Step 4.5 (Optional): Download S3
* You only have to do this if you're going to be modifying the code that handle uploads.
* You can come back and set this part up later.
* But if you want to modify the uploading code, then follow [these directions](https://github.com/KevinWorkman/StaticVoidGames/wiki/Local-S3).

### Step 5: Download Eclipse
* Go to the [eclipse downloads](https://www.eclipse.org/downloads/) page and download a copy of Eclipse.
* You want the one that says "Eclipse IDE for Java EE Developers".
* Eclipse comes as a .zip file that you can just unzip anywhere. Inside that directory should be an Eclipse executable that you can run to open Eclipse.
* Eclipse will prompt you to specify a workspace directory, which is where Eclipse will store settings and projects. Choose anywhere you want.

### Step 6: Open the StaticVoidGames project
* From eclipse, go to File -> Import -> Maven -> Existing Maven Projects
* The Root Directory should be the StaticVoidGames project directory, which contains a pom.xml file.
* Eclipse should "see" the pom.xml file, which is where the Maven project is specified. Check it and hit the Finish button.
* This will import StaticVoidGames as a Maven project into your Eclipse workspace. You can now edit Static Void Games code!

### Step 7: Run mvn eclipse:eclipse
* You might have noticed that the project contains some compiler errors. That's because we still have to generate some files that the project needs.
* To do this, cd a command prompt to the StaticVoidGames directory (the one that contains pom.xml).
* Type "mvn eclipse:eclipse" (without the quotes) and hit enter.
** This will generate some files that the project needs.
* Back in Eclipse, right-click the StaticVoidGames project and click "refresh".
* Then right-click the project again, go to the Maven menu, click "Update Project", and then click OK.
* This should get rid of any compiler errors. Congratulations, you're the owner of a shiny new Static Void Games!

### Step 9: Point the code to your local database
* In eclipse, double-click the "local.properties" file.
* Change the database.location to point to the StaticVoidGamesDerbyDB directory you unzipped in step 4.
* If you're using your own S3 from step 4.5, change those settings now too.

### Step 10: Tell Eclipse about Tomcat (optional, see alternate Step 11)
* Go to the Servers tab. If you don't see the Servers tab, then click Window -> Show View -> Other -> Server -> Servers. 
* Once you're on the Servers tab, right-click inside the Servers tab, select the New menu, and click Server.  Under the Apache directory, choose "Tomcat v8.0 Server", then click the Next button.
* Change the "Tomcat installation directory" to wherever you unzipped Tomcat. navigate to the folder where you unzipped Tomcat, then click Finish.
* Now you should see your Tomcat server inside the Servers tab.
* Double-click the Tomcat server to open up the Server options tab.
* Under "Server Locations", make sure the "Use Tomcat installation" option is selected.
* Under "General Information", click the "Open launch configuration" link. Go to the Arguments tab, then add "-XX:MaxPermSize=256m" (without the quotes) to the VM arguments.
* Click OK and then exit the Server options tab.

### Step 11: Run the code!
* Now that you have Tomcat configured through eclipse, you can right-click the StaticVoidGames project, then click "Run As", then "Run on Server". Select your Tomcat server and click finish.
* This will install Static Void Games on your Tomcat server. It might take a couple minutes.
* When that finishes, Eclipse might launch the page in its own browser. Just close that tab, as the Eclipse browser doesn't really render everything correctly.
* Open a web browser and go to http://localhost:8080/StaticVoidGames/
* That should take you to the homepage of your local copy of Static Void Games!

### Step 11 (alternate)
* If you don't want to interact with Tomcat through eclipse, you can also run the code by exporting the project as a war file.
* Right-click the project, click "Export...", then choose "WAR file" underneath the "Web" directory. Click next, then choose where the war file should go, then click finish. Then copy that war file into your Tomcat webapp directory and restart Tomcat.
* When that finishes, open a web browser and go to http://localhost:8080/StaticVoidGames/

Step 12: Change the code
* In eclipse, try changing something. This is just to test things out, so keep it small. Try adding some extra content to the frontpage.
* Run the code again (by repeating Step 11) and see your changes!

***

From here, you can start modifying the Static Void Games source. Take a look at the [issues page](https://github.com/KevinWorkman/StaticVoidGames/issues) for ideas, or create your own issues!

When you've made a change you want to see on the live site, [make a pull request](https://help.github.com/articles/using-pull-requests)!