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







