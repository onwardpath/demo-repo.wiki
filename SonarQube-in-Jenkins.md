**Configure sonarqube in Jenkins:**
*  In the Jenkins login Screen.
Login with Jenkins Username/Password: YourUsername/*****
* Left side of the jenkins screen, Click **Manage Jenkins -> Manage Plugin**.
* In the Available Tab section search for sonarqube and **install Sonarqube Scanner** for Jenkins.
* After logging into Jenkins go to Manage Jenkins -> Configure Setting and Search for Sonarqube Section.
![image](https://user-images.githubusercontent.com/54889782/76416176-93a29d80-63c0-11ea-82e6-d251e3376410.png)
* Click Add SonarQube.
![image](https://user-images.githubusercontent.com/54889782/76416243-b2a12f80-63c0-11ea-8cb1-6f2970a0bc0b.png)
* Click Save.
* Go to **Manage Jenkins ->Global Tool Configuration**.
![image](https://user-images.githubusercontent.com/54889782/76416374-feec6f80-63c0-11ea-94ee-b864f8db40c3.png)
* After click SonarQube Scanner installation Provide value similar like below and click Save.

![image](https://user-images.githubusercontent.com/54889782/76416467-293e2d00-63c1-11ea-8f57-f2d0c3fa0be4.png)

* Now, click the corresponding project (Jobs) in Jenkins Dashboard and click configure in left side.
![image](https://user-images.githubusercontent.com/54889782/76416543-4bd04600-63c1-11ea-9e45-219690fd853e.png)
* In the Configure Screen, Go to the Post Build steps and click Execute SonarQube Scanner from Post-Build Steps.
![image](https://user-images.githubusercontent.com/54889782/76416682-8934d380-63c1-11ea-826e-88b8c313a621.png)
![image](https://user-images.githubusercontent.com/54889782/76416709-99e54980-63c1-11ea-8de8-a76cf3df5e3e.png)

* Below are the details should be present in the properties files and placed in the corresponding file mentioned in the **Path to Project Properties** in the post build steps andclick save.
![image](https://user-images.githubusercontent.com/54889782/76416809-c8fbbb00-63c1-11ea-9296-be5b35800767.png)

* Now make sure whether the sonarqube is running. if not start the sonarqube by **SONARINSTALLDIRECTORY/bin/ windows-x86-64/StartSonar.bat**
* Once sonarqube gets started, Click Build Now in the corresponding project where sonarqube gets configured.
![image](https://user-images.githubusercontent.com/54889782/76416960-ff393a80-63c1-11ea-88c3-60bad6e9ba98.png)

* Check the console output .it will do code analysis and will give you the URL for sonarqube where we can see our analysis report.
![image](https://user-images.githubusercontent.com/54889782/76417226-84bcea80-63c2-11ea-9053-3085a0337c89.png)
![image](https://user-images.githubusercontent.com/54889782/76417306-a7e79a00-63c2-11ea-8d68-39a653dce25e.png)

**NOTE:BELOW IS THE GITHUB LOCATION WHERE YOU CAN GET THE SAMPLE MAVEN PROJECT WITH CONFIGURING SONARQUBE.**
https://github.com/onwardpath/sonarqube/
***








