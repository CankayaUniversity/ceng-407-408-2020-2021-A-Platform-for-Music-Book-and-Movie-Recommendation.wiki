# 1. INTRODUCTION
## 1.1 Version Control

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

TC ID	        Requirements	Priority	Scenario Description
LG.AW.01	3.2.2	        H               Enter existing ‘admin’ user id in the database and valid password.
LG.AW.02	3.2.2	        H	        Enter existing ‘admin’ user id in the database and invalid password.
LG.AW.03	3.2.2	        H	        Enter non-existing ‘admin’ user id in the database and valid password.
LG.AW.04	3.2.2	        H	        Enter non-existing ‘admin’ user id in the database and invalid password.
LG.UW.01	3.2.2	        H	        Enter existing ‘user’ user id in the database and valid password.
LG.UW.02	3.2.2	        H	        Enter existing ‘user’ user id in the database and invalid password.
LG.UW.03	3.2.2	        H	        Enter non-existing ‘user’ user id in the database and valid password.
LG.UW.04	3.2.2	        H	        Enter non-existing ‘user’ user id in the database and invalid password.

## 6.2	Register (RG)	
### 6.2.1 Sub features to be tested:	
###  6.2.1.1 User (RG.UW)
The users should be able to register to the system.

### 6.2.2 Test Cases	
TC ID	Requirements	Priority Scenario Description
RG.UW.01	3.2.3	H	Enter non-existing username and non-existing email information in the database with valid password information.
RG.UW.02	3.2.3	H	Enter non-existing username and non-existing email information in the database with invalid password information.
RG.UW.03	3.2.3	H	Enter non-existing username and existing email information in the database with valid password information.
RG.UW.04	3.2.3	H	Enter non-existing username and existing email information in the database with invalid password information.
RG.UW.05	3.2.3	H	Enter existing username and non-existing email information in the database with valid password information.
RG.UW.06	3.2.3	H	Enter existing username and non-existing email information in the database with invalid password information.
RG.UW.07	3.2.3	H	Enter existing username and existing email information in the database with valid password information.
RG.UW.08	3.2.3	H	Enter existing username and existing email information in the database with invalid password information.
RG.UW.09	3.2.3	H	Enter username and/or email input field empty.
RG.UW.10	3.2.3	H	Enter special username booked for admin with remaining fields are acceptable.
RG.UW.11	3.2.3	H	Enter special email booked for admin with remaining fields are acceptable.

## 6.3	Questionnaire (QA)
### 6.3.1 Sub features to be tested
### 6.3.1.1 Questionnaire to be filled (QA.UW)
The users should be able to fill and submit the questionnaire.

### 6.3.2 Test Cases	
TC ID	Requirements	Priority Scenario Description
QA.UW.01	3.2.6	H	 Submit a full questionnaire.
QA.UW.02	3.2.6	H	 Submit an totally empty questionnaire.
QA.UW.03	3.2.6	H	 Submit the questionnaire with one or more empty answers.

## 6.4	Change Password (CP)
### 6.4.1 Sub features to be tested	
### 6.4.1.1 User Changing Password (CP.UW)
The users should be able to change their password by entering their old password and new password twice in order to change their password.

### 6.4.2 Test Cases	
TC ID	Requirements	Priority Scenario Description
CP.UW.01	3.2.5	H	 Change password with the correct old password and acceptable new password.
CP.UW.02	3.2.5	H	 Change password with the incorrect old password and acceptable new password.
CP.UW.03	3.2.5	H	 Change password with correct old password and unacceptable new password.
CP.UW.04	3.2.5	H	 Change password with incorrect old password and unacceptable new password.

## 6.5	Forgot Password (FP)
### 6.5.1 Sub features to be tested	
### 6.5.1.1 User Forgot Password (FP.UW)
The users should be able to change their passwords they forgot by entering their email to get a recovery link to reset their old passwords on browser environment.

### 6.5.2 Test Cases	
TC ID	Requirements	Priority Scenario Description
FP.UW.01	3.2.4	H	 Enter email information with existing email in the database.
FP.UW.02	3.2.4	H	 Enter email information with non-existing email in the database.
FP.UW.03	3.2.4	H	 Enter email information with invalid email address. 

## 6.6	Browser (BS)
### 6.6.1 Sub features to be tested	
### 6.6.1.1 Searching for item (BS.UW)
The users should be able to search a movie, music, or book from the browser page.

### 6.6.2 Test Cases	
TC ID	Requirements	Priority Scenario Description
BS.UW.01	3.2.9	M	 Search with item name of existing item in the database.
BS.UW.02	3.2.9	M	 Search with item category of existing category in the database.
BS.UW.03	3.2.9	M	 Search with item genre of existing genre in the database.
BS.UW.04	3.2.9	L	 Search with item name of non-existing item in the database.
BS.UW.05	3.2.9	L	 Search with item category of non-existing category in the database.
BS.UW.06	3.2.9	L	 Search with item genre of non-existing genre in the database.
BS.UW.07	3.2.9	M	 Empty search

## 6.7 Rating (RA)
### 6.7.1 Sub features to be tested	
### 6.7.1.1 Rating items (RA.UW)
The users should be able to vote from 1 to 5 stars from the details page.

### 6.7.2 Test Cases	
TC ID	Requirements	Priority Scenario Description
RA.UW.01	3.2.10	M	 Rate the recommended item by selecting a decimal number from 1 to 5.
RA.UW.02	3.2.10	M	 Rate the recommended item by selecting an integer number from 1 to 5.
RA.UW.03	3.2.10	M	 Leave the rating area empty.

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

TC ID	Requirements	Priority Scenario Description
BT.UW.01	3.2.7	M	 Profile button is pressed. 
BT.UW.02	3.2.7	M	 Logout button is pressed.
BT.AW.01	3.2.11	H	 Database update button is pressed.
BT.AW.02	3.2.11	H	 Model retrain button is presses.

# 7.	Detailed Test Cases



