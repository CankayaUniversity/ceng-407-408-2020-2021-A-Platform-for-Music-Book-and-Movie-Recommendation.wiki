
# TABLE OF CONTENTS	

[1- INTRODUCTION](#1--introduction)

[1-1-	Purpose](#1-1-purpose)

[1-2-	Scope of Project](#1-2-scope-of-project)
	
[1-3-	References](#1-3-references)

[1-4-	Overview of the Document](#1-4-overview-of-the-document)

[2- OVERALL DESCRIPTION](#2--overall-description)

[2-1- Product Perspective](#2-1--product-perspective)

[2-1-1- Development Methodology](#2-1-1--development-methodology)

[2-2- User Characteristic](#2-2--user-characteristic)

[2-2-1- Users](#2-2-1--users)

[3- REQUIREMENTS SPECIFICATION](#3--requirements-specification)

[3-1- External Interface Requirements](#3-1--external-interface-requirements)	

[3-1-1- User Interfaces](#3-1-1--user-interfaces)

[3-1-2- Hardware Interfaces](#3-1-2--hardware-interfaces)
	
[3-1-3- Software Interfaces](#3-1-3--software-interfaces)

[3-1-4- Communication Interfaces](#3-1-4--communication-interfaces)

[3-2- Functional Requirements](#3-2--functional-requirements)

[3-2-1-	Main Page](#3-2-1-main-page)

[3-2-2-	Login Page](#3-2-2-login-page)	

[3-2-3-	Registration Page](#3-2-3-registration-page)	

[3-2-4-  Forgot Password Page](#3-2-4--forgot-password-page)	

[3-2-5-	Change Password Page](#3-2-5-change-password-page)	

[3-2-6-	Questionnaire Page](#3-2-6-questionnaire-page)	

[3-2-7-	Profile Page](#3-2-7-profile-page)

[3-2-8-	Recommendations Page](#3-2-8-recommendations-page)

[3-2-9-	Browser Page](#3-2-9--browser-page)	

[3-3-	Performance Requirement](#3-3-performance-requirement)	

[3-4-	Software System Attributes](#3-4-software-system-attributes)	

[3-4-1-	Usability](#3-4-1-usability)	

[3-4-2-	Adaptability](#3-4-2-adaptability)

[3-4-3-	Maintainability](#3-4-3-maintainability)	

[3-4-4-	Portability](#3-4-4-portaility)	

[3-4-5-	Performance](#3-4-5-performance)	

[3-5-	Safety Requirement](#3-5-safety-equirement)	

[REFERENCES](#references)	


# 1- INTRODUCTION
## 1-1-	Purpose
The purpose of this document is to describe the system which is called QuiRec. This platform aims to make recommendations for books to read, movies to watch and music to listen to. This documentation includes detailed information about requirements of the project. It showcases the function and interface requirements as well as the performance requirements and the security requirements. The constraints of this project are also added to the description of the requirements. 

## 1-2-	Scope of Project
In the existing recommender systems, the users who want to get personalized recommendations upon the books, movies and music tend to use multiple different platforms. This situation leads up to the waste of time for the user. This project comes in handy to reduce the time wasted on getting the recommendations. Since the project combines 3 different recommendation mediums into one single recommendation platform called QuiRec. 

The purpose of QuiRec is to combine 3 different recommendation systems into one to give simultaneous recommendations for books, movies and music. With this the expected time spent on getting the personalized recommendation will be diminished. 

The platform will be implemented on a web application and a native android application to support all types of users. 

## 1-3-	References
Varolgunes, E., Sarı, E. E., İpek Y., Serimer P. (2020). Literature Review for a Platform for Music, Book and Movie Recommendation. Retrieved from Github:https://github.com/CankayaUniversity/ceng-407-408-2020-2021-A-Platform-for-Music-Book-and-Movie-Recommendation/blob/main/LiteratureReview_Group07.pdf

## 1-4-	Overview of the Document
The documentation consists of 3 chapters. The first chapter is for the introduction and the main aspects of the project. Second and third chapters have more detail upon the details about the project. Each chapter focuses on different areas of the project. Second chapter is dedicated to the explanation of the product perspectives and user characteristics. Meaning the non-technical requirements of the project is explained in chapter 2. In chapter 3 the technical requirements of the project is listed within five different aspects of the technicalities. These details are listed for the software engineers and to guide them through the project to achieve the correct product.

# 2- OVERALL DESCRIPTION
## 2-1- Product Perspective
QuiRec is a recommendation platform which will be developed both as a web application and a mobile application for Android Operating System (OS). With this platform, users can receive personalized recommendations upon the books, music, and movies without using three different platforms to receive recommendations on three different items. (Varolgüneş, Sarı, İpek, & Serimer, 2020)


### 2-1-1- Development Methodology
Software Development Life Cycle (SDLC) is a process for analyzing and planning, designing, developing, testing and deploying a system. There are multiple SDLC models. (Balaji & Murugaiyan, 2012) Waterfall software development model is one of the most-used SDLC models in the software development industry.  It is the linear development model because it consists of sequential phases. In this approach, the entire process of software development is considered as a single project. (Aparna, 2020) Besides, the waterfall development model has faster project deliverance. Figure 1 shows the implementation of waterfall development model.


![Resim1bitirme](https://user-images.githubusercontent.com/63639460/101063514-eef66a80-35a3-11eb-8f40-88ef925fcd2b.png)


                Figure 1: Waterfall Development Model (Aparna,2020)






Waterfall development model requires that project requirements are clear at the very beginning.  This methodology divides project development time within the phases, and each phase should be completed before moving to the next phase. Each phase is completed with a specific software product. At the end of all phases, it is expected that the software project has become available and applicable.
The waterfall development model has been chosen as the development methodology of the QuiRec project because the project’ requirements were clear from the project planning phase. Also, since the project development time is divided between the phases, this helps focus better on each phase individually. 
## 2-2- User Characteristic
### 2-2-1- Users
* Users must have a browser on a personal computer (PC) or another smart device which has a browser to use the QuiRec platform as a web application.
* Users must have a smart device which has an Android OS having version over 8 to use the QuiRec platform as a mobile application.
* Users must have access to the internet and must have any other devices required to use applications.
* Users must know how to use a web browser and/or mobile applications.

# 3- REQUIREMENTS SPECIFICATION
## 3-1- External Interface Requirements
### 3-1-1- User Interfaces
The user can get recommendations for any kind of music, books and movies, using the recommendations page in the application. The user must have an account to use the application. If not, users can easily register from the registration page. If a user needs to change something from their profile he/she can change easily. The user can logout from his/her account after his/her job is finished.
### 3-1-2- Hardware Interfaces
**Server Side**
For the first stage, the server will have a large hard disk enough to hold 5000 user data and up to 10000 music, book and movie information gathered online. It can be increased later if necessary.

**Client Side**
Any personal computer which supports any type of browser would be acceptable to use QuiRec as a web application. 
Any smart device which supports any type of browser or supports mobile applications would be acceptable to use QuiRec as a mobile application.
### 3-1-3- Software Interfaces
**Server Side**
For the first stage, the database is designed enough to keep records of 5000 users, and up to 10000 music, book and movie records. It can be increased later if necessary. Any other software interface is inessential. 

**Client Side**
The web application developed will be accessible over any browsers that run on any OS, supporting at least HTML version 5 and having Java enabled.
The mobile application developed will be accessible over any browsers that run on Android OS, supporting at least HTML version 5 and having Java enabled. It also will be accessible on the application store supporting Android version 8 and higher.
### 3-1-4- Communication Interfaces
The default communication protocol for data transmission between server and the client is Transmission Control Protocol/ Internet Protocol (TCP/IP). At the upper-level HyperText Transfer Protocol (HTTP, default port=80) will be used for communication between the web server and client.

# 3-2- Functional Requirements
### 3-2-1-	Main Page
The first page that will meet the user in the application will be the main page. This page will introduce the application to the user and with the links, the user is directed to the login or registration pages.


### 3-2-2-	Login Page
The user on the login page is directed to the recommendations page by activating her/his account with her/his username or email and password. The other option in this page is, if the user does not have an account, he/she can use the register link in this page and directed to the registration page to create an account for the application. Also, if the user forgets his/her password, he/she can easily change his/her password with clicking the link displayed on the login page. 

### 3-2-3-	Registration Page
In this page, the user can register by filling the required information which are email address, username, and password. After filling in the required information, the user can continue and register to the application.

### 3-2-4-      Forgot Password Page
The  forgot password page, which is accessed over clicking the link displayed on the login page, allows the user to change his/her password. The user will be directed to this page using the link sent by the system to the user’s mail address.

### 3-2-5-	Change Password Page
In this page, there are two text areas that the user needs to fill.  The first area is for the user to type the new password he/she sets. The second area is for the user to re-enter the new password specified by the user for confirmation. After changing the password, the user can activate his/her account with the new password.  

### 3-2-6-	Questionnaire Page
This page is where  the user’s preferences are gotten. First, the user must select AT LEAST one of the songs, movie or book genres. Then the user will choose which style of the selected genre they want to get recommendations for. After, the system will direct to the recommendations page to show the list of recommendations.  


### 3-2-7-	Profile Page
The profile page shows the user profile in the application and the user can make changes in his/her profile in this page. Also, the user can change his/her account password with the pop up in the page.  After the user makes the changes with the “save” button, the user can save his/her profile and return back to the main page. 

### 3-2-8-	Recommendations Page
Recommendations based on the preferences made by the user on the questionnaire page are shown to the user on this page. From this page, the user can view the music, books and/or movies recommended by the application. If the user asks for a new list of recommendations, he/she can go to the questionnaire page with the “change my recommendation” option, answer the questions again, and get the type and genres of recommendations  he/she want. 

### 3-2-9-	 Browser Page
This page helps users to see all movies, books, and music in the database of the application that he/she prefers. The user needs to select the type of the movie, book, or music that he/she wants to see and after the page shows all types of the selection that the user makes. 

## 3-3-	Performance Requirement
In order to accomplish user satisfaction, the pages of the system needs to be changed smoothly. If the necessary information is provided; sign up, login, logout, and listing recommendations operations will take no more than 5 seconds. Stable internet connection should be established. The minimum requirements for the system to run smoothly is:
1.	CPU: Intel i5-8250U or upper version.
2.	RAM: 8GB or more.
3.	Operating System: Windows7 or upper. GNU/Linux.


## 3-4-	Software System Attributes
### 3-4-1-	Usability
GUI will be designed to make users comfortable and familiar with the mobile and web application. Applications will be simple and comprehensible so that people from different groups of ages can use the applications.  

### 3-4-2-	Adaptability
Since the system consists of one user type, there is no challenge with the adaptability.

### 3-4-3-	Maintainability
Having regard to the received feedback, new features and improvements can be implemented to the project. 

### 3-4-4-	Portability
The web application of the project will run properly on all web browsers. The mobile application of the project will run on Android versions 8 and higher.

### 3-4-5-	Performance
The recommendation system should not be working unless the user filled out the questionnaire to get recommendations. 
## 3-5-	Safety Requirement
To provide the security of the application, the users will not have direct access to the database. Users have to choose their passwords at least 8 characters long and the passwords must include upper-lower case letters, a number, and a symbol. All passwords will be hashed, and the hashed forms will be stored in the database. Authentication will be observed. 
Also, secure network protocol TCP/IP protocol in PostgreSQL will be used. With access tokens, the users will only have access to their own accounts, not the other users’.


















# REFERENCES

Aparna. (2020, October 2020). Which Approach Is Best For Your Project: Waterfall Vs Agile Methodology? (Mobile App Daily) Retrieved from Mobile App Daily: https://www.mobileappdaily.com/waterfall-and-agile-methodology-comparison

Balaji, s., & Murugaiyan, S. (2012). WATEERFALLVs V-MODEL Vs AGILE: A COMPARATIVE STUDY ON SDLC . International Journal of Information Technology and Business Management, 26-30.

Varolgüneş, E., Sarı, E. E., İpek, Y., & Serimer, P. (2020, October). Literature Review for a Platform for Music, Book and Movie Recommendation. Retrieved from Github: https://github.com/CankayaUniversity/ceng-407-408-2020-2021-A-Platform-for-Music-Book-and-Movie-Recommendation/blob/main/LiteratureReview_Group07.pdf




