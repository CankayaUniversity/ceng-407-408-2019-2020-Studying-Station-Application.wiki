# ÇANKAYA UNIVERSITY
##  FACULTY OF ENGINEERING
##  COMPUTER ENGINEERING DEPARMENT
### ****SOFTWARE DESIGN DOCUMENT****
###  STUDYING STATION APPLICATION
### GÖZDE İLHAN, YASİN GÖKÇE ŞAHİN, BARIŞ KAYA
### 13.12.2019
### TABLE OF CONTENTS
### INTRODUCTION ………………………………………………………… 3
### ARCHITECTURE DESIGN …………………………………………… 4
### DESIGN ………………………………………………………………………13
### REFERENCES ……………………………………………………………… 15
# 1.	INTRODUCTION
## 1.1 PURPOSE
It is a platform where people can see suitable environments and collective working areas that they are looking for in order to study. They can actively score these environments thanks to the comments and scores given by people who have been to these environments or have been there at that moment, and can also talk to each other with this platform. It will be available for only students. They must enter their education information like their university, department, and class. Additionally, students can study together the same courses if they want. Thus, more effective studying environment is can be created.
## 1.2 SCOPE OF PROJECT
To decide this project idea, it must be more efficient and find out sense of work for university students. From the moment students start university, they can meet and socialize with new people and at the same time we aim to find suitable working environment and suitable study places where they can work this application also provides a chat environment that allows students to communicate with each other interactively. Thanks to this environment, they can talk to each other, determine where they will work together, make comments and ratings about these places and make other users who use the application have an idea. When designing this mobile application, it is aimed that the application will work on all operating systems. So this application will be cross-platform. As a result, the main target is that students do not need to be in the same school or get to know each other when they talk or exchange ideas.
Today most people use mobile devices. Many things can be solved without the need for a computer thanks to mobile applications. At the same time, these applications provide ease of access and save time. In this way, people work with less effort. Target group of our mobile application is to students and to influence their school and social life at the same time.
In the applications made before, we can only comment on the places and offer points or chat only. Our application aims to combine these two features and carry these features into the educational life.
As a result, we will present an application that will be useful for both social and education.
## Motivation 
We are a group of senior students in computer engineering department who are interested in cross platform mobile application. The aim of our cross-platform is to save time and labor. At the same time, today's technology is advancing in this direction, and we, as computer engineers, have to keep up with this technology. When writing this application we chose Xamarin cross platform programming language. And we did the necessary C # research. We chose Xamarin because they are constantly innovating in this field and they have enough technology in terms of the opportunities they provide us.
# 2. ARCHITECTURE DESIGN
We planned to use Scrum, an agile software development methodology, to manage the project. For each iteration, the fast run time must be equal because scrum is an agile development method. Our project team should have a daily meeting every morning which should be maximum 15 minute. Scrum has three main roles which are product owner, scrum master and development team. Product owner is the person who delivers the requirements, scrum master is the person who manages the development team again for this project are the students in our project. The development team is the group of developers working on the project according to the program, that is, the students in our graduation project. The scrum method for this project has several advantages and disadvantages for us, but the advantages are greater for our limited time in this project, so it is more useful.

https://user-images.githubusercontent.com/49075817/70797703-14e49700-1db6-11ea-935a-c6d12e4389d3.png

__Figure-1 Work Plan__

Our weekly work program is divided into research and documentation parts. This work plan shows the work intervals and what subjects each person in the team will do research on. At the same time, the time intervals are in weeks, and these week intervals are scheduled according to the required documentation. Each sprint should be completed within the specified time intervals in work plan and has unique tasks.
After completing researching and release at the end of each sprint, if there are any tasks which are not completed, we used the period from the next week until this sprint was over.

## 2.1 CLASS DIAGRAM

https://user-images.githubusercontent.com/49075817/70797707-1615c400-1db6-11ea-9bcc-100151dd3346.jpg

__Figure-2 Class Diagram__

Figure 2 shows information about connections between the systems within the mobile application.Students Class is the main system, which contains other systems.
It is responsible for connections between other systems such as Location and Places and Chats.User class represents all the users who use the application. Chat Class provides to connection between the users and also chat each other. Location and Places Class represent that allows users to instantly share locations and rate and comment on added locations. Session Manager Class represents in which users and user information is temporarily held and saved, as well as category numbers of activity titles. Activity Title Class of activity headers that users create as a result of the connection between users.
## 2.2 Architecture Design 

### ****2.2.1 Profile Management****

****Summary:****
This system is used by users. Users can login, register, and update personal information and exit from the system. In addition to this, each users can delete their own account.

****Actor:**** Users

****Precondition:**** Users must run the program.

****Basic Sequence:**** 

1.User must register if s/he doesn’t have an account.
 
2.Each e-mail address must be unique.

3.Users shall login to the system by entering his/her e-mail and password.
 
4.Students can update his/her personal information by selecting Update Profile button from Options menu.

5.User can exit from the system by selecting exit button.
 
****Exception:**** Database connection can be failed.
 
****Post Conditions:**** None

****Priority:**** Medium

### ****2.2.2 Options Menu****

****Summary:**** Users can add media, update information (editing) and open settings.
 
****Actor:**** Students (Users)

****Precondition:**** Users must be logged in and selected options button.

****Basic Sequence:****
 
1.Users selects options button.
 
2.Users can continue application button from Exit options menu.
 
3.Users can change and add their own media by selecting Add Media from options menu. 

4.Users can display and change information by selecting Edit Information button from option menu.
 
5.Users can view and change the settings of the application by pressing the setting button.

6.Users can exit from the system by selection exit button. 

****Exception:**** None 

****Post Conditions:**** None 

****Priority:**** Medium

### ****2.2.3 Location and Places Menu****

****Summary:**** Users can add current location and give score any location in this option.

****Actor:**** Students (Users)

****Precondition:**** Users must be logged in and select location menu.

****Basic Sequence:****

1.Users selects Location and Places button.

2.Users can add location from Add Location button.
 
3.Users can delete their location from Delete Location button.

4.Users can change location information by selecting Change Location button. 

5.Users can score the places by selecting Giving Score button.

6.Users can back to the main menu by selection exit button. 

****Exception:**** Maps Connection  

****Post Conditions:**** None 

****Priority:**** High
### ****2.2.4 Chats Menu****

****Summary:**** Users can access previous conversations and start new conversations with other users.

****Actor:**** Students (Users)

****Precondition:**** Users must be logged in and select Chats Options.

****Basic Sequence:**** 

1.Users selects Chats button.

2.Users can start to chat other users from Start Chats button. 

3.Users identify chat topic then start chat with this subject. 

4.Users can see date of conversation from Chat Date.

5.Users can see status of conversation. 

6.Users can back to the main menu by selection exit button. 

****Exception:****  FireBase Setup and Connection 

****Post Conditions:**** None 

****Priority:**** High

### ****2.2.5 Activity Titles Menu****

****Summary:**** Users can specify the event topic and view the event time and address.

****Actor:**** Students (Users)

****Precondition:**** Users must be logged in and select Activities Options.

****Basic Sequence:**** 

1.Users selects Activities button.

2.Users can specify the title of activity.

3.Users can identify the date of activity. 

4.Users can see and provide activity location.

5.Users can back to the main menu by selection exit button. 

****Exception:****  Database Connection

****Post Conditions:**** None 

****Priority:**** High

## 2.3 ACTIVITY DIAGRAM


https://user-images.githubusercontent.com/49075817/70797688-12823d00-1db6-11ea-8f7c-99d7989da07f.jpg

__Figure-3 Activity Diagram__

Figure 3 shows how to start application processes in our activity diagram. Users must be registered to use the application. The user must register to start using the application. Those who are registered should log into the application. Mail address and password must be entered correctly. Place and chat interface is initialized on the topics chosen by the user.

#3. DESIGN

In this application, there are two main components of the system which have their own sub-systems. Firstly and most important is graphical user interface design. This design has many sub systems. Secondly environment design. This environment design part about maps for location and places in our application.

## ****3.1 Graphical User Interface (GUI) Design****

GUI design is responsible for interaction between the users and the system. There are six sub-systems in this design which are Login Page, Main Page, Location Page, Course-Department(Activity Page), Chat Page and Options Page. Login Page is a start page, user can register, login and exit from the system. Secondly, the user login is redirected to the main page after successful. With the main page loading, the user can switch from this page to the options page, chat page, location and places page and finally to the activity page. If the user select Options page then change and add media, editing information finally change settings, update profile. User select Location and places page then user can add current location, remove and change location, finally giving score of these places. User select chat page then user start chat other users and provide previous conversation. Finally course and activity page users add activity titles then add date and location for this title in this page.

## ****3.2 Environment Design****

Environment Design is responsible for managing environment which the user interacts with. This environment design includes maps and the user can make instant location sharing with these maps. In addition, these maps can make comments about the places registered with the environmental design and can rate these places. The maps in this environmental design generally focus on places for education and study purposes. The reason is for the purpose of the application.

# 4.REFERENCES

[1]Cross-platform
https://www.sapho.com

[2]Xamarin
https://dotnet.microsoft.com https://www.toptal.com 
https://en.wikipedia.org

[3]Mobile Application 
https://www.techopedia.com

[4]Graphical User Interface 
https://docs.microsoft.com/tr-tr/xamarin/xamarin-forms/user-interface/