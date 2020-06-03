# TEST PLAN

## INTRODUCTION

**Version Control**

**Version No**----------**Description of Changes Date**

1.0	First Version----------	May 7, 2020

2.0	Second Version---------	May 15,2020

**Overview**

The use case of Studying Station Application users namely registered and admin had been controlled in SRS document will be tested.

**Scope**

This document corresponds to the test plan, test design specifications, and test scenarios test plan of usage scenarios.

**Terminology**----------**AcronymDefinition**

GUI ----------Graphical User Interface(GUI)
	

VERSION 1 : 
 -The code written was debugged. 

- Pages, page transitions and content were tested. 

- Also pages and GUI were tested. 

- Deployed with Android emulators. 

- Current Location option was removed. 

 
  
VERSION 2 : 

- Firebase Realtime Database was used. 

- Database, methods adapted to Realtime frontend.  

- Database and codes are harmonized. 

- Data transitions and Data binding were provided. 










## FEATURES TO BE TESTED

This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

**Graphical User Interface (GUI)**

**Crate Event**





## ITEM PASS/FAIL CRITERIA

**Exit Criteria**

Describe under what conditions the testing of the product is considered successful.

  Some examples are:

•	100% of the test cases are executed

•	94% of the test cases passed

•	All High and Medium Priority test cases passed



**REFERENCES**

[1] 	Group16_SRS_V2.0, May 7, 2020 
 
## TEST DESIGN SPECIFICATIONS

**Graphical User Interface (GUI)**

**Subfeatures to be tested**

_Admin (GUI.ADLG)_

_Student (GUI.STLG)_


**Test Cases**

Here list all the related test cases for this feature

**TC ID**--------**Requirements**---------**Priority**--------**Scenario Description**

LG.AD.01-----------3.1.-----------------H---------------Choose Admin Button, operations will be displayed.

LG.ST.02-----------3.2------------------H---------------Choose Student Button,…
…			

Create Event (CE)

**Subfeatures to be tested**

Admin (AU.AD)---Create Event or join 



Student (AU.ST)------ Chat or choose place or give feedback 





**Test Cases**

Here list all the related test cases for this feature.

### Detailed Test Cases

**LG.AD.01**

**TC_ID**

**LG.AD.01**

**Purpose**-------------Enter a valid admin user id and password

**Requirements**--------3.1

**Priority**------------High.

**Estimated Time Needed**-------------1 Minutes

**Dependency**-------------------Add User test cases should pass

**Setup**------------------------An admin user should be created.

**Procedure**		

-------------------[A01] Go to login page.

-------------------[A02] Enter a valid admin user id.

-------------------[A03] Enter the valid password for this user

-------------------[A04] Click on the “Login” button.

-------------------[V01] Observe that the login is successful and the admin page appears
				
----------------------Cleanup-------Logout

**LG.ST.01**


**TC_ID**
	
**LG.ST.01**

**Purpose**--------------Enter a valid student user email and password

**Requirements**---------3.1

**Priority**-------------High.

**Estimated Time Needed**-------1 Minutes

**Dependency**----------Add User test cases should pass

**Setup**---------------An student user should be created.

**Procedure**
		
----------------[A01] Go to login page.

----------------[A02] Enter a valid student email.

----------------[A03] Enter the valid password for this user

----------------[A04]Enter the college information

----------------[A05] Click on the “Sign Up” button.

----------------[V01] Observe that the login is successful and the events page appears
	
-----------------Cleanup--------Logout

## RESULTS and CHANGES 

The project was developed with Xamarin. 

SQLite was originally used as the database for our project. But since it was more effective, it started to use Firebase.
 
There are 4 tables in overview, These are : 

USER :   

Firebase Email Authentication 

 Firebase Storage 

 Email Addreses are unique. 

PHOTO : 

 To add a Profile Photo,URL. 

EVENT : 

 Date is taken according to event id.
 
CHAT : 

 Users login and open a room. 

 Via Realtime, everyone can chat. 

 
SETTINGS AND FEEDBACK  : 

Set the name, surname, college name, and department of Users. 

Comments and Rating. 









# 5. REFERENCES

[1] Cross-platform

 https://www.sapho.com

[2] Xamarin

 https://dotnet.microsoft.com https://www.toptal.com 

 https://en.wikipedia.org

[3] Mobile Application 

https://www.techopedia.com

[4]Graphical User Interface 

https://docs.microsoft.com/tr-tr/xamarin/xamarin-forms/user-interface/












