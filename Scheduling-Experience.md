User can schedule the experience with checking the Schedule option in enable experience page when creating new experiences.

![Enable Scheduling](https://user-images.githubusercontent.com/54889782/73267051-3bdc1880-41fe-11ea-9a21-323a700696b6.png)

**Implement TimeZone Feature in Experience Scheduling Page:**
It requires new development to implement timezone functionality to be displayed in experience schedule page.

![timezone](https://user-images.githubusercontent.com/54889782/73267052-3bdc1880-41fe-11ea-8ea9-04f5373ac45a.png)

**Implementation Steps:**
1.	Update status value as scheduled when user is selected as “Schedule” option in enable experience page.
2.	Update start date, end date and timezone value to the experience table using its experienceid.
3.	In Webservice, if the experience status is scheduled then we should be validating the value such as startdate,enddate and timezone from the experience table and display the corresponding experience in the webservice resultset.   
