
****ÇANKAYA UNIVERSITY FACULTY OF ENGINEERING COMPUTER ENGINEERING DEPARMENT****


****SOFTWARE REQUIREMENTS SPECIFICATION****

****STUDYING STATION APPLICATION****

BARIŞ KAYA, GÖZDE İLHAN, YASİN GÖKÇE ŞAHİN

22.11.2019



****TABLE OF CONTENTS****
1.	INTRODUCTION
2.	OVERALL DESCRIPTION 
3.	REQUIREMENTS SPECIFICATION
4.	REFERENCES






# 1.	INTRODUCTION

## 1.1 PURPOSE
It is a platform where people can see suitable environments and collective working areas that
they are looking for in order to study. They can actively score these environments thanks to the comments
and scores given by people who have been to these environments or have been there at that moment, and can
also talk to each other with this platform. It will be available for only students. They must enter their 
education information like their university, department, and class. Additionally, students can study together 
the same courses if they want. Thus, more effective studying environment is can be created.

## 1.2 SCOPE OF PROJECT
To decide this project idea, it must be more efficient and find out sense of work for university students.
 From the moment students start university, they can meet and socialize with new people and at the same time 
we aim to find suitable working environment and suitable study places where they can work This application 
also provides a chat environment that allows students to communicate with each other interactively.
 Thanks to this environment, they can talk to each other, determine where they will work together, 
make comments and ratings about these places and make other users who use the application have an idea.
 When designing this mobile application, it is aimed that the application will work on all operating systems.
 So this application will be cross-platform. As a result, the main target is that students do not need to
 be in the same school or get to know each other when they talk or exchange ideas.
       Today most people use mobile devices. Many things can be solved without the need for a computer 
thanks to mobile applications. At the same time, these applications provide ease of access and save time.
 In this way, people work with less effort. Target group of our mobile application is to students and to
 influence their school and social life at the same time.
        In the applications made before, we can only comment on the places and offer points or chat only.
 Our application aims to combine these two features and carry these features into the educational life.
       As a result, we will present an application that will be useful for both social and education.





## 1.3 REFERENCES

     [1]Cross-platform https://www.sapho.com

     [2]Xamarin https://dotnet.microsoft.com https://www.toptal.com 

     https://en.wikipedia.org

     [3]Mobile Application https://www.techopedia.com




## 1.4 OVERVIEW OF THE DOCUMENT 
The second part of the document describes functionalities of the Studying Station Application. 
This application provides to comment on the places and offer points or chat. Our application aims to combine 
these two features and carry these features into the educational life.

       
# 2.	OVERALL DESCRIPTION
## 2.1 Product Perspective
 The chat section is important for students to communicate easily with each other. 
Students will strengthen their social aspects while at the same time providing a convenient environment
 in which to study. And so they make new colleagues. Chat section has three options, continue chat,
 remove chat and select chat. If the students want to chat, they can enter the “Select Chat’’ and then 
decide to chat partner. When the students keep going on a chat they used ‘’Continue Chats” options.
 If the students don’t want to chat somebody, they can select the ‘’Remove Chat’’.
          The location section provides us with effective and brief information about 
the environments to be studied. In this way, they will know both the noise level and the quality of the service.
 They will also be able to view the study areas on the map so that students can find them easily.
 Our support with the map will save them time.  It will be an effective application since it makes
 the study more social and it will make it easier for students to share information. Location section
has four options, add location, remove location, change location and score place.If there is an suitable environment, students can add this location.The environment is not suitable like noisy or not appropriate for studying,
this place can remove or change.When the students want to see environments’ score and comment,
they can see score of place that it scored before by students.

## 2.1.1 Development Methodology
For developing the project, we have planned to use Scrum which is an agile software
development methodology. Scrum is incremental and iterative. In scrum, main work is
divided into sprints which should be completed within a certain period of time which could.
Over time, many projects started to fail due to problems such as the projects becoming larger and more complex,
but the users could not see the big picture and did not fully meet their requirements, the rapid changes
in technology and the rapid change of requirements and the inability to integrate it into our project.
Thus, managing the project process became an important issue and the "Agile Software Development Manifesto" is occurred.

What is this Agile Software Development Manifesto? Rather than process, it is based on individuals being
 more interactive, responding to the software rather than comprehensive documentation, collaboration with
the user rather than contract bargaining, rather than sticking to a plan. Thus, changing requirements became
 acceptable even in the final phase of the project, shorter notifications reduced error margin and the running
 software was presented to the user, the owner and the software developers worked together throughout the process, providing information exchange because it was based on face-to-face communication.

What is Scrum? Scrum; Agile is one of the project management methodologies. Used to manage complex software processes.
 In doing so, it breaks the whole; it follows a repetitive method. It ensures the achievement of the target
 through regular feedback and planning. In this sense, it has a need oriented and flexible structure.
As it is shaped according to the needs of the user, it provides structuring according to the feedback of the users. Communication and teamwork are very important. Therefore, we aimed to use scrum.
Scrum is based on 3 basic principles;
Transparency; The progress of the project, problems, developments should be visible to everyone.
Check; The progress of the project is checked regularly.
Adaptation; The project should be able to adapt to any changes that may be made.

Cross-platform development is the ability to build and deliver apps that can run across multiple device platforms,
 such as iOS, Android, and the Universal Windows Platform. Beyond mobile, it is the process of creating software, applications, or services that can run on more than one platform or operating system.
Cross-platform development is the key to giving users software access across devices and platforms.
In the past, it was enough for an app to work on a single platform, but today people expect apps that work across all devices and platforms. To stay relevant, companies will need to be able to provide employees with apps that run on any device—whether desktop, laptop, or mobile—and deliver seamless user experiences anywhere employees choose to work. There are several different approaches to cross-platform development, including creating different versions of the same application, with each designed to work on different operating systems, such as Apple and Microsoft. Another popular strategy is to make specific parts of an application abstract in order to allow it to work within different software environments. This is often defined as “platform agnostic”, meaning the application doesn’t support any specific platform. Cross-platform development enables companies to create low-cost custom apps that are secure, stable, easy to maintain, and easy to iterate—providing a faster development cycle that frees IT departments from the long timelines of traditional app development projects.

## 2.2 User Characteristic

### 2.2.1. Participants 

__2.2.1.1. Participant must be students that they can registered on the application.__

__2.2.1.2. Participant must enter course, university, class and department information.__

__2.2.1.3. Participant must score the place.__



## 3.2  Functional Requirements

### 3.2.1  Profile Management Use Case 

****Use Case:****

•	Sign In

•	Sign Up

•	Exit

****Diagram:****
https://user-images.githubusercontent.com/49075817/69453038-236dfe80-0d74-11ea-87b5-8527c73aff11.jpg
				    
****Brief Description:****
  In Profile Management diagram (Figure 1) explains the basic operations which is related to entering system of participant. Participants are able to use the following function: Exit. Participants can also use the Login function and Sign Up functions.




****Initial Step by Step Description:****

1.Participant shall login to the system using e-mail address and password.

1.2.If the password is invalid for the participant e-mai address, participant should re-login.

2.Participants can open the app and create a new record

2.1.Fill in registration information

2.1.1. If records are already exist change information and should re-sign up. 

3. Participants can exit from the system. 

### 3.2.2  Options Menu Use Case 

****Use Case:****

•	Settings

•	Add Media

•	Edit Information

•	Exit

****Diagram:****
https://user-images.githubusercontent.com/49075817/69453043-27018580-0d74-11ea-827b-a32e9dca19ef.jpg
                       
			 
				            
****Brief Description:****

  In Options Menu diagram (Figure 2) explains the basic operations which is related to Options Menu. Participants are able to use the following function: Exit. Participants can also use the Settings function, Add Media function and Edit information.

****Initial Step by Step Description:****

1.	Participant can use and select settings and then change application settings.

    2.   Participants can open Add Media function.

           2.1. Add new media

           2.2. Remove exist media

           2.3. Change Profile Picture
                 
    3.    Participant use Edit information function and change information, editing.

    4.    Participants can exit from the options menu. 

### 3.2.3  Main Page Use Case 

****Use Case:****
•	Options

•	Chats Page

•	Location Page

•	Start Chat

•	Course and Department Page

•	Show Profile





****Diagram:****
https://user-images.githubusercontent.com/49075817/69453047-2832b280-0d74-11ea-9358-c83054d2bc18.jpg
			 

****Brief Description:****

  In Main Page diagram (Figure 3) explains the basic operations which is related to Main Menu. Participants are able to use the following function: Options, Chats Page, Location Page, Start Chat, Course and Department Page and Show profile functions.

****Initial Step by Step Description:****

1.	Participant can use and select options and go to the options page.

    2.   Participants can select Chats function and go to the Chats Page.

    3.    Participant use Location function and go to the Location Page.

    4.    Participants can start chat function.

            4.1. Starting new chat immediately with select other user.

     5.    Course and Department Page function leads to this page.
     6.     Participant can select show profile function and go to the selected other user profile page.
### 3.2.4  Location Page Use Case

****Use Case:****

•	Add Location

•	Remove Location

•	Change Location

•	Score Place

****Diagram:****

https://user-images.githubusercontent.com/49075817/69453055-29fc7600-0d74-11ea-83c7-20277c6618d5.jpg

****Brief Description:****

  In Location Page diagram (Figure 4) explains the basic operations which is related to Location menu . Participants are able to use the following function: Add location can also use the Remove location function, Change location function and give score with score place function.

****Initial Step by Step Description:****

1.	Participant can use Add location and with this function immediately adding current location.

    2.   Participants can remove currently location with Remove Location function.

    3.   Participant use change location function and change currently location.

    4.   Participants can giving scores for place with score place function.


### 3.2.5  Chat Page Use Case 

****Use Case:****

•	Continue Chat

•	Remove Chat

****Diagram:****
https://user-images.githubusercontent.com/49075817/69453070-308aed80-0d74-11ea-8982-f0d449bb7e11.jpg
			          	        
****Brief Description:****

  In Chat Page diagram (Figure 5) explains the basic operations which is related to Chat page. Participants are able to use the following function: Continue Chat function and Remove Chat functions.

****Initial Step by Step Description:****

1.	Participant can use Continue chat and with this function continue chatting with a previously chat user.

2.	Participants can remove previously chat window with Remove chat function.


### 3.2.6  Course and Department Page Use Case 

****Use Case:****

•	Add Department

•	Add Course

•	Change 

•	Delete



****Diagram:****
https://user-images.githubusercontent.com/49075817/69453066-2f59c080-0d74-11ea-9784-818c0787ecb3.jpg
			          	   


****Brief Description:****

  In Course and Department Page diagram (Figure 6) explains the basic operations which is related to Course and Department Page. Participants are able to use the following function: Add department, Add Course, Change and Delete functions.





****Initial Step by Step Description:****

    1.  The participant can use the add department function and add which department he / she is  currently studying in his / her school.

    2.   Participants can remove previously searched course with delete function.

    3.   Participants can change previously searched course with change function.

    4.   Participants can instantly add the course they want to search with the add function.








***

***

***

***

***
