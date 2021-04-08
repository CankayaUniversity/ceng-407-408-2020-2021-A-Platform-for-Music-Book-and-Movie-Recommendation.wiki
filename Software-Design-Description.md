# CHAPTER 1: INTRODUCTION
## 1.1.	Purpose

The purpose of this document is to describe the Quirec system. This platform aims to make recommendations for books to read, movies to watch and music to listen to. This documentation includes detailed information about the designing aspects of the project. It shows the architectural design and the use case realization of the QuiRec system. 

## 1.2.	Scope

The QuiRec will be the first recommender system that combines the mostly used recommender systems. The complete design descriptions of the system will be given in this documentation. 
## 1.3.	Overview of document

This document consists of 3 chapters. The chapter one gives out the scope and the purpose of the document. Chapter two gives detailed information about the architecture design. The subchapters of chapter two consists of the design approach, used technologies, class diagrams of the system, architecture design of QuiRec and last but not least the activity diagram of the system. Chapter three has further information on the user related design descriptions. User Interface (UI) Design Descriptions and the screen shots of the UI system is given. 

# CHAPTER 2: ARCHITECTURE DESIGN
## 2.1 Architecture Design Approach
Primary purpose of the QuiRec project is to build a platform which combines recommendations of multiple items and presents them to users. The architecture of the project is designed with the aim of building and developing a system which meets users with maximum capacity and performance, and presents them fulfilment recommendations.  
Functionality of the system will be conducted with focusing to the user interfaces, and focusing to the communication between the client and server. The user interfaces are designed considering the user experiences, simplicity, effectiveness, and comprehensibility. Also, for performance monitoring it is important to understand the user's satisfaction. In further sections, designs are explained in detail.

## 2.2 Technologies Used
Web application of the QuiRec project will be developed:

●	using the Java programming language and Spring Boot framework in the backend part, with using the PostgreSQL for database management and Hibernate for ORM framework; 

●	using the HTML, CSS, JavaScript programming language and the Vue.JS and Vuetify JS frameworks in the frontend part; 

●	using the Python programming language and TensorFlow machine learning platform for recommendation models and functions.  
Mobile application of the Quirec project will be developed:

●	using the same recommendation models and functions with the web application;

●	using the Kotlin for Android development.


## 2.3 Class diagram


![1](https://user-images.githubusercontent.com/63639460/103136122-acb9d800-46ce-11eb-8b4e-153ef4537fb0.png)

Figure 1: The Class Diagram for User

![2](https://user-images.githubusercontent.com/63639460/103136135-d07d1e00-46ce-11eb-9ba2-dbdb76c8480b.png)

Figure 2: The class Diagram For Admin

##2.4 Architecture Design of QuiRec System

The QuiRec platform will serve up to users and admins. The main purpose of the system is to recommend their favorite genre of movie, books and music to users. The admin will use the system for monitoring the effectiveness of the recommendation model and making necessary updates on the database and recommendation model. 
Users can register and login to the system; select or change preferences, receive recommendations, see recommendations in detail and rate the recommendations from 1 to 5 (1->Not related, 5-> Highly related compared to user preferences), which will be used for measuring the recommendation performance, change password information in the system, and logout from the system. Using the system, users can also see all movies, books and music which the system has, and perform a search operation without changing their preferences.  
The system is responsible for making recommendations according to user preferences.

![3](https://user-images.githubusercontent.com/63639460/103136174-205be500-46cf-11eb-860a-576b62ccf430.png)

figure 3: The Use Case of User and System

Table 1: The Position Action of User

//to be updated

Initially, the admin will be registered to the system automatically by the system developer. The admin will login to the system, monitor the performance of the model, update the database and retrain the recommendation when it is required, and logout from the system.

![4](https://user-images.githubusercontent.com/63639460/103136222-7892e700-46cf-11eb-9041-b8855cacb4e3.png)

Figure 4: The Use Case of Admin and System

Table 2: The position-Action of Admin

//TBU

##2.5 Activity diagram

![5](https://user-images.githubusercontent.com/63639460/103136251-c4459080-46cf-11eb-9ca2-dc3a11683f8d.png)

Figure 5: Activity Diagram of User

![6](https://user-images.githubusercontent.com/63639460/103136258-d8898d80-46cf-11eb-9b91-a303422a2bc3.png)

Figure 6: Activity Diagram of Admin

#CHAPTER 3: USE CASE REALIZATION
##3.1. UI Design Descriptions
The QuiRec project has eleven (11) different pages which are exemplified with UI screenshots and explained below. Both the web application and mobile application of the project will carry the same UI designs and descriptions. This part of the document contains only the screenshots designed for web application, but the mobile application will be developed with the same design, just by converting the designs applicable for a mobile device. Explanations of the designs will be the same for both the web and mobile applications. 

###Main Page: 
The application meets the user on this page. In this page, the main description of the platform is displayed to the user, and with “login” and “sign up” buttons, the user is directed to a related page.

![7](https://user-images.githubusercontent.com/63639460/103136273-01aa1e00-46d0-11eb-99c3-86eef2ccc03f.png)

Figure 7: Main Page of QuiRec

###Registration Page:

It is required for users to register to the system to use it. If they are not already registered, they will register to the system by providing necessary information displayed on the screen, which are “username”, “email address”, “password”, and “password(again)”. If the user is already registered, they will easily switch to the login page by clicking the “login” button. 

![8](https://user-images.githubusercontent.com/63639460/103136306-4f268b00-46d0-11eb-9f3e-b83ea85b6f60.png)

Figure 8: Registration Page of QuiRec

###Login Page: 


Registered users will use this page to enter the system by filling two text areas: first one is “email/username” information, which allows users to enter the system whether with email addresses or usernames; second one is “password” information. If the user forgets his/her password, they will click to the “forgot password” button. And if a user is directed to the login page, but is not registered to the system, they will easily switch to the registration page by clicking the “sign up” button.  

![9](https://user-images.githubusercontent.com/63639460/103136345-9a409e00-46d0-11eb-8062-91a614cb98cb.png)

Figure 9: Login Page of QuiRec

###Forgot Password Page:

When the user clicks to the “forgot password” button on the login page, a pop-up text area will be displayed on the screen. The user will enter his/her email address in this page, and will click the “reset your password” button. And the system automatically sends an email to the user. By clicking on the link sent on the email, the user will be directed to the forgot password page.  In this page, the user will change his/her password by entering his/her e-mail and a new password two times, and save by clicking the save button.

![10](https://user-images.githubusercontent.com/63639460/103136367-cb20d300-46d0-11eb-8593-2be0e969c97b.png)

Figure 10: Forgot Password Page of QuiRec

###Change Password Page:

This page contains 3 text-boxes. User fills the first box with his/her current password. After that s/he enters his/her new password and re-enters it. When s/he clicks the “Change Your Password” button, changes will be made.

![11](https://user-images.githubusercontent.com/63639460/103136382-edb2ec00-46d0-11eb-8410-173194b0a008.png)

Figure 11: Change Password Page of QuiRec

###Questionnaire Page:

This page contains 3 parts with checkboxes. User will check the related boxes to specify his/her preferences. When s/he clicks the ‘Submit My Preferences’ button, database will be updated and the necessary changes will be saved. User will be directed to Recommendations Page.

![12](https://user-images.githubusercontent.com/63639460/103136392-0b805100-46d1-11eb-8aba-f0584fd587d1.png)

figure 12: Questionnaire Page of QuiRec

###Recommendations Page:

The recommended music, movies and books are displayed on this page. User will be directed to the details page which contains detailed information of these when s/he clicks on them.

![13](https://user-images.githubusercontent.com/63639460/103136403-2ce13d00-46d1-11eb-8c1c-7bea6b4c3b79.png)

Figure 13: Recommendations Page of QuiRec

###Profile Page:

The user can show his/her personal information and change his/her password or preferences, after these processes s/he will be directed to the recommendations page.

![14](https://user-images.githubusercontent.com/63639460/103136424-6a45ca80-46d1-11eb-8c74-1b35f9e4baca.png)

Figure 14: Profile Page of QuiRec

###Browser Page:

Music, movies and books are displayed on this page. S/he enters a string to the Search Button and the related music, movie or book will be displayed on the screen. S/he will be directed to the details page if s/he clicks on them.

![15](https://user-images.githubusercontent.com/63639460/103136443-919c9780-46d1-11eb-84f4-d20cff3e918a.png)

Figure 15: Browser Page of QuiRec

###Administration Page:

The admin will make the monitoring of the recommendation model’s performance.  The admin can update the database, retrain the model by clicking the related buttons. S/he can log out from the page.

![16](https://user-images.githubusercontent.com/63639460/103136462-b2fd8380-46d1-11eb-8293-70aabfeaacc0.png)

Figure 16: Administration Page of QuiRec

###Details Page:

The user can see the detailed information of the music, movies or books. S/he can rate them from 1 up to 5. S/he will be directed to the main page when s/he clicks on the ‘Go Back To Main Page’ button.

![17](https://user-images.githubusercontent.com/63639460/103136480-cf012500-46d1-11eb-879f-ccddc9e03b2a.png)

Figure 17: Details Page of QuiRec

##3.2. Sequence Diagrams

The user provides necessary information, which is displayed on the screen and required by the server, to register to the system. The interface sends that information to the server. The server makes verification of the information provided by the user using the database. And if required conditions for registration are held, the server inserts the user to the database, and returns an OK message in the verification acknowledgement. Then the user is registered to the system. Else if the required conditions are not held, the server does not save the user to the database, and returns an ERROR message in the verification acknowledgement. Then the user is not registered to the system. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.	
Initially, the admin will be registered to the system automatically by the system developer. So s/he does not have to use and make requests from the registration page.

![18](https://user-images.githubusercontent.com/63639460/103136490-f2c46b00-46d1-11eb-862f-78d6cd0e4d3a.png)

Figure 18: User Registration Sequence Diagram

The user provides necessary information, which is displayed on the screen and required by the server, to login to the system. The interface sends that information to the server. The server makes verification of the information provided by the user using the database. If the user is registered to the system, which means s/he has information already saved in the database, and if the information coming from the interface matches with the information in the database, the server returns an OK message in the verification acknowledgement. Then the user is logged in to the system. Else if the required comparisons are not matched, the server returns an ERROR message in the verification acknowledgement. Then the user is not logged in to the system. With OK return messages, the user is directed to their recommendations page, and with ERROR messages, proper messages will be displayed on the screen so that the user understands that they are not logged in to the system.

The admin also logs to the system with the process and sequence explained above. Only difference between the user and admin is, while users are directed to the recommendations page when the return messages are OK, the admin will be directed to the administration page. 

![19](https://user-images.githubusercontent.com/63639460/103136519-1c7d9200-46d2-11eb-80f8-e76e031e6774.png)

Figure 19: Login Sequence Diagram


The user enters necessary email information, which is displayed on the pop-up screen in the login page and required by the server, to send a mail changing link to the user. The interface sends that information to the server. The server makes verification of the information provided by the user making data querying inside the users table. As a result of the query, if a matching data is found, which means the user is registered to the system, the server will send a mail to the user’s address which includes a routing link to change his/her password, and the server returns an OK message in the mail sent acknowledgement. And if no matching data is found, which means the user is not registered to the system, the mail will not be sent, and the server returns an ERROR message in the mail sent acknowledgement. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.
If the user receives a mail, they will click to the link inside the mail, and will be directed to the password changing page. The user enters necessary password information, which is displayed on the screen and required by the server, to change his/her password. The interface sends that information to the server. And if required conditions for insert operation are held, such as user verification of user’s operation, the database will be updated with new password information. So the user’s password will be changed. And if verification is failed, the database will not be updated. Then the result of the request will be sent to the interface in the update acknowledgement. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.
Since the admin will be registered to the system automatically by the system developer, the change password operations also will be held by the system developer. So password change using the interface will not be available for the admin.

![20](https://user-images.githubusercontent.com/63639460/103136535-446cf580-46d2-11eb-86b6-7670a705ada8.png)

Figure 20: User Forgot Password Sequence Diagram

The user enters necessary password information, which is displayed on the screen and required by the server, to change his/her password. The interface sends that information to the server. The server makes verification of the information provided by the user making data querying inside the users table. As a result of the query, if a matching data is found, it will be updated with new password information. So the user’s password will be changed. And if no matching data is found, the database will not be updated. Then the result of the request will be sent to the interface in the verification acknowledgement. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.	
Since, the admin will be registered to the system automatically by the system developer, the change password operations also will be held by the system developer. So password change using the interface will not be available for the admin.

![21](https://user-images.githubusercontent.com/63639460/103136552-6c5c5900-46d2-11eb-81de-3662a31b2636.png)

Figure 21: User Change Password Sequence Diagram

When the user opens the recommendations page, the interface sends the user information to the server. The server makes required verifications, such as access token verification, to allow users to see personalized recommendations.  Result of the verification will be sent to the interface by the system in the verification acknowledgement. If an error is returned from the server, the information sending step will be skipped by the interface and a proper error message will be displayed. If no error is returned from the server, the interface will send the user information again to the server. With this information, the server will query the database to find a matching record in the database. Then, the result of the query, the server either produces and sends recommendation items to the interface or returns an empty response. If the interface receives an empty response, it will display a proper message on the screen which routes the user to the questionnaire page. Else if the interface receives recommendation items, the user will see these recommendations on the screen.

![22](https://user-images.githubusercontent.com/63639460/103136565-8a29be00-46d2-11eb-8e98-3182dcc3b407.png)

Figure 22: User Recommendations Page Sequence Diagram

From the details page, the user will see the detailed information about the selected movie, book or music record. To achieve this, the user selects an item from the interface, the interface transfers selected record information to the server, and the server will query the database to find a matching record in the database. Then, the result of the query will be passed to the interface. If any matching is achieved, the user will see the selected item details on the screen, but if no matching is achieved, a proper message for the situation will be displayed.
If the item is displayed properly to the user, the user will see the rating area on the screen. From this area, users will rate the recommendation from 1 to 5, 1 means not related with preferences, 5 means highly related with preferences, by selecting the related rate option. Then, the interface will send the rate information to the server, and the server inserts the rate information in the related database table, and returns an OK message in the insert acknowledgement. Then the rating information of the recommendation is saved to the system. Else if any problem occurs during the insertion process, the server does not save the rating information to the database, and returns an ERROR message in the insert acknowledgement. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.

![23](https://user-images.githubusercontent.com/63639460/103136582-b04f5e00-46d2-11eb-810e-abb5198b8a54.png)

Figure 23: Details Page Sequence Diagram

From the questionnaire page, the user will select their preferences according to what they would like to receive recommendations about.  And if required conditions for insert operation are held, such as user access token verification,  the server inserts the selections to the database, and returns an OK message in the insert acknowledgement. Then the preferences of the user are saved to the system. Else if the required conditions are not held, the server does not save the preferences to the database, and returns an ERROR message in the insert acknowledgement. Then the preferences of the user are not saved to the system. With OK return messages, the user is directed to their recommendations page, and with ERROR messages, proper messages will be displayed on the screen so that the user understands that the recommendation preferences are not saved.	

![24](https://user-images.githubusercontent.com/63639460/103136605-daa11b80-46d2-11eb-83d5-2e008550b2d0.png)

Figure 24: Questionnaire Page

From the browser page, the user will see all the movie, book and music records available in the database. To achieve this, the system will proceed as if the keywords are null, and the server will query the database to find all records in the database, and return all items to the interface. Then all items will be shown to the user. Also, from this page, the user can search through the records available in the database. To achieve this, the user needs to enter keywords on the search bar according to what they want to search, and the interface transfers those keywords to the server, and the server will query the database to find a matching record in the database. Then, the result of the query will be passed to the interface. If any matching is achieved, the user will see these items on the screen, but if no matching is achieved, a proper message for the situation will be displayed.  

![25](https://user-images.githubusercontent.com/63639460/103136615-fad0da80-46d2-11eb-9fd9-3ca8185dac21.png)

Figure 25: Browser Page Sequence Diagram

When the admin opens the administration page, the interface sends the user information to the server. The server makes access token verification, to control if the user is the admin.  Result of the verification will be sent to the interface by the system in the verification acknowledgement. If an error is returned from the server, the information sending step will be skipped by the interface and a proper error message will be displayed. If no error is returned from the server, the interface will send the user information again to the server. After this step, the server will query the database to find rating information according to categories. Then, the result of the query, the server either sends rating information to the interface, or returns an empty response. If the interface receives an empty response, it will display a proper message on the screen. Else if the interface receives rating information, the user will see these information on the screen.
When the admin selects the database update option on the screen, the interface sends the user information to the server. Since database update affects the system as a whole, this operation is restricted with the admin. So, another access token verification will be performed by the server to control if the user is admin. Result of the verification will be sent to the interface by the system in the verification acknowledgement. If an error is returned from the server, the database update processes will be skipped by the interface and a proper error message will be displayed. If no error is returned from the server, the server will continue with database update processes. Result of the update operation will be sent to the interface by the system in the update acknowledgement. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.
When the admin selects the retrain model option on the screen, the interface sends the user information to the server. Since model retraining affects the system as a whole, this operation is restricted with the admin. So, another access token verification will be performed by the server to control if the user is admin. Result of the verification will be sent to the interface by the system in the verification acknowledgement. If an error is returned from the server, the model retraining processes will be skipped by the interface and a proper error message will be displayed. If no error is returned from the server, the server will continue with model retraining processes. Result of the retraining operation will be sent to the interface by the system in the retraining acknowledgement. With return messages, proper messages will be displayed on the screen so that the user understands the response of their requests.

![26](https://user-images.githubusercontent.com/63639460/103136634-14722200-46d3-11eb-9844-3ff6156ef528.png)

Figure 26: Admin Sequence Diagram

REFERENCES

