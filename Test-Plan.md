# 1. INTRODUCTION
## 1.1 Version Control

![version](https://user-images.githubusercontent.com/48836119/115036164-ec9f0800-9ed5-11eb-8167-f4aafd30b551.png)

## 1.2	Overview	
With this test plan the recommendation platform called QuiRec will be tested. Tests will be applied to the web application features. Functional, performance and security requirements of the system will be tested with this test plan.

## 1.3	Scope	
Scope is the latest version up to date of System Requirements Specifications document and the System Design Specifications document.

# 2.	FEATURES TO BE TESTED	
## 2.1	Login (LG)	
This feature is used by the “admin” and “user” type users in order to enter the platform to use further features of the system.
## 2.2	Register (RG)	
This feature is used by new users for signing up to the system in order to use the further features of the system.
## 2.3	Questionnaire (QA)
This feature is used by the registered users in order to get their personalized recommendations. The questionnaire asks them their preferences. 
## 2.4	Change Password (CP)
In case the users would like to change their passwords, they can use this feature. 
## 2.5	Forget Password (FP)
In case the users forget their passwords, they can use this feature to get a new password. 
## 2.6	Browser (BS)
This feature is for registered users to find other movies, books, and music that they might enjoy. They can see the detailed information of the item. 
## 2.7	Rating (RA)
This feature is for registered users to give feedbacks to the items recommended by the system. 
## 2.8    Buttons (BT)
This feature is used for page navigations and performing required actions throughout the QuiRec.
# 3.	FEATURES NOT TO BE TESTED	
Loading tests will not be applied to the system with this test plan. Also, accuracy of the data gathered from online resources will not be tested. 
# 4.	ITEM PASS/FAIL CRITERIA	
If an item is functioning the way it is described in SRS and SDD, then the item passes the test case; else the item fails. There might be some further time or performance constraints for certain items which are going to be explained further.
## 4.1	Exit Criteria	
If all the High and Medium priority cases are passed the product is considered to be successful.

# 5.	REFERENCES	
[1]	SRS
[2]	SDD

# 6.	TEST DESIGN SPECIFICATIONS	
## 6.1	Login (LG)	
### 6.1.1 Sub features to be tested: 	
### 6.1.1.1	Admin (LG.AW)
The admin should be able to login into the system. The page opened after login operation should be related to the Admin Features.
### 6.1.2.2 User (LG.UW)
The users should be able to login into the system. The page opened after login operation should be related to the User Features.
### 6.1.2 Test Cases	
![login](https://user-images.githubusercontent.com/48836119/115036705-6afbaa00-9ed6-11eb-838c-5ca175dbddcb.png)

## 6.2	Register (RG)	
### 6.2.1 Sub features to be tested:	
###  6.2.1.1 User (RG.UW)
The users should be able to register to the system.

### 6.2.2 Test Cases	
![register](https://user-images.githubusercontent.com/48836119/115036696-69ca7d00-9ed6-11eb-830b-0474ec6a5570.png)

## 6.3	Questionnaire (QA)
### 6.3.1 Sub features to be tested
### 6.3.1.1 Questionnaire to be filled (QA.UW)
The users should be able to fill and submit the questionnaire.

### 6.3.2 Test Cases	
![quest](https://user-images.githubusercontent.com/48836119/115036708-6b944080-9ed6-11eb-850b-742056c70325.png)

## 6.4	Change Password (CP)
### 6.4.1 Sub features to be tested	
### 6.4.1.1 User Changing Password (CP.UW)
The users should be able to change their password by entering their old password and new password twice in order to change their password.

### 6.4.2 Test Cases	
![chagepwd](https://user-images.githubusercontent.com/48836119/115036700-6a631380-9ed6-11eb-83d1-d4deff2e2a84.png)

## 6.5	Forgot Password (FP)
### 6.5.1 Sub features to be tested	
### 6.5.1.1 User Forgot Password (FP.UW)
The users should be able to change their passwords they forgot by entering their email to get a recovery link to reset their old passwords on browser environment.

### 6.5.2 Test Cases	
![forgotpwd](https://user-images.githubusercontent.com/48836119/115036703-6afbaa00-9ed6-11eb-9997-fb227302cea1.png)

## 6.6	Browser (BS)
### 6.6.1 Sub features to be tested	
### 6.6.1.1 Searching for item (BS.UW)
The users should be able to search a movie, music, or book from the browser page.

### 6.6.2 Test Cases	
![browser](https://user-images.githubusercontent.com/48836119/115037001-b1510900-9ed6-11eb-826e-ac69b7050803.png)

## 6.7 Rating (RA)
### 6.7.1 Sub features to be tested	
### 6.7.1.1 Rating items (RA.UW)
The users should be able to vote from 1 to 5 stars from the details page.

### 6.7.2 Test Cases	
![rating](https://user-images.githubusercontent.com/48836119/115036995-b0b87280-9ed6-11eb-8975-28830cb70782.png)

## 6.8 Buttons (BT)
### 6.8.1 sub features to be tested
### 6.8.1.1 Profile Button (BT.UW)
Whenever the “profile” button is pressed the profile page should be shown.
### 6.8.1.2 Logout Button (BT.UW)
Whenever the “logout” button is pressed the profile page should be shown.
### 6.8.1.3 Database Update Button (BT.AW)
Whenever the “database update” button is pressed by the admin, required action in order to update database should be taken.
### 6.8.1.4 Model Retrain Update Button (BT.AW)
Whenever the “model retrain” button is pressed by the admin, required action in order to retrain the recommender system should be taken.
### 6.8.2 Test Cases
![buttons](https://user-images.githubusercontent.com/48836119/115037002-b1e99f80-9ed6-11eb-9055-bac87e86191e.png)

# 7.	Detailed Test Cases
[DetailedTestCases_Group07.pdf](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-A-Platform-for-Music-Book-and-Movie-Recommendation/files/6325830/DetailedTestCases_Group07.pdf)

#8. Test Results
The tests are completed between the 25th of May and the 28th of May. Total of 90 test is conducted and all test cases have passed the test. The Test process is done continuously. After an error occurred in the testing process tester go back to the code and fixed the issue and re-done the test. This ensured us to have a %100 success rate in our tests. In the following tables you can observe the individual test cases and finally the summary of the tests.
### Individual Test Cases
![Ekran Resmi 2021-05-27 23 09 05](https://user-images.githubusercontent.com/63639460/119890674-cb9fed00-bf40-11eb-9cf7-1e0061b04d7a.png)
![Ekran Resmi 2021-05-27 23 10 20](https://user-images.githubusercontent.com/63639460/119890658-c773cf80-bf40-11eb-9ed7-5834b2461b2b.png)
![Ekran Resmi 2021-05-27 23 09 44](https://user-images.githubusercontent.com/63639460/119890663-c93d9300-bf40-11eb-9498-e4f5e6c1c0b6.png)
![Ekran Resmi 2021-05-27 23 09 28](https://user-images.githubusercontent.com/63639460/119890667-ca6ec000-bf40-11eb-9834-f83d30e8ed86.png)

![Ekran Resmi 2021-05-27 23 09 15](https://user-images.githubusercontent.com/63639460/119890672-cb075680-bf40-11eb-9bfd-b1eb5b97ccdc.png)
 ###Summary of Test Cases
![Ekran Resmi 2021-05-27 23 07 52](https://user-images.githubusercontent.com/63639460/119890668-ca6ec000-bf40-11eb-8cde-f8ca136f4f6d.png)
