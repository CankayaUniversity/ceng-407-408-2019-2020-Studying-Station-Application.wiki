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

Subfeatures to be tested

Admin (AU.AD)---Create Event or join 



Student (AU.ST)------ Chat or choose place or give feedback 





**Test Cases**

Here list all the related test cases for this feature.

### Detailed Test Cases

**LG.AD.01**

**TC_ID	**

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
