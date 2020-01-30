Step 1 - Download the Log4j library

If you are using Maven 2 for your project, you do not need to download the binary. You can simply declare it as a dependency in your Maven 2 pom.xml and Maven will grab the library for you. Declare it as follows

<dependency>
	<groupId>log4j</groupId>
	<artifactId>log4j</artifactId>
	<version>1.2.17</version>
</dependency>

Step 2 - Import the jar file into your web project
If your using Maven 2, you can skip this step; after declaring the dependency, Maven will put the jar file in the proper place automatically when you build.
Import the log4j jar file into your project WEB-INF/lib directory so that it will be on the classpath for your web application.
http://www.java2s.com/Code/Jar/l/Downloadlog4j1217jar.htm

Step 3 - Create Log4j Properties file
•	In Eclipse, right click on the src folder
•	Select New -> Others -> file 
•	Create file with name log4j.properties and add below property setting in file
•	# Root logger option
•	log4j.rootLogger=INFO, file
•	
•	# Direct log messages to a log file
•	log4j.appender.file=org.apache.log4j.RollingFileAppender
•	
•	#Redirect to Tomcat logs folder
•	#log4j.appender.file.File=${catalina.home}/logs/logging.log
•	
•	log4j.appender.file.File=C:\\log\\webpersonifyem.log
•	#log4j.appender.file.File=C:\\Program Files\\Apache Software Foundation\\Tomcat 7.0\\geologs\\webpersonifyem.log
•	log4j.appender.file.MaxFileSize=10MB
•	log4j.appender.file.MaxBackupIndex=10
•	log4j.appender.file.layout=org.apache.log4j.PatternLayout
•	log4j.appender.file.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} UTC %-5p %c{1}:%L - %m%n
•	
•	Make sure before you commit in GitHub log file location need to be changed to server location


Step 4 - Put logging code in your classes

The last thing you need to do is drop some logging code in a class and test this whole setup.
Add the following to the imports section of your java code:
import org.apache.log4j.Logger;
Add the following at the top of your class in the global section (just under the line that declares your class public class Whatever extends Whatever {. Change the name of the class in the getLogger method call, of course. Name it the same as the class you're dropping this code into.
static Logger log = Logger.getLogger(MyClassName.class);
Apache Commons Logging
If you want to use Apache commons logging, instead add the following imports:
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
And then declare the logger like so:
private static final Log log = LogFactory.getLog(MyClassName.class);
Throw some logging statements in your code somewhere where you know they'll be fired right away when you run your app. For example:
log.trace("Hello World!");
log.debug("How are you today?");
log.info("I am fine.");
log.error("I am programming.");
log.warn("I love programming.");
log.fatal("I am now dead. I should have been a movie star.");

format to store logger in our application
logger.info('['+orgname+']' + '['+ username + ']' + "Redirect Saved in db for experience id = " + experience_id);
Expected Output will be 
2020-01-30 15:57:15 UTC INFO  ExperienceController:130 - [zomato][Bala Murugan]Redirect Saved in db for experience id = 413


Step 5 - Run your app and make sure it works
Finally, run your app and make sure it works. You should see log lines in your file where you setup your appender. If it doesn't work, just review these steps a little more carefully and fiddle with it.