![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/cankaya.png)

# Department of Computer Engineering

# The Visual Asset Management System

# Software Design Document


**Merve ŞANLI 201411057**

**İrem Yavuz 201411067**

**Muhammed Turgut 201611691**


![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/content%20sdd.png)


### List of Figures
 **Figure 1** Deployment Diagram

 **Figure 2** Database Diagram of the Project

 **Figure 3** Use Case Diagram of the Project

## 1. Introduction
The introduction of the Visual Asset Management System includes purpose, scope of the project, a glossary and an overview.

### 1.1 Purpose
The main aim of this software design document is providing the details of project titled as “The Visual Asset Management System”.
The target audience is personnel of Cankaya University. The system’s purpose is to facilitate and manage school assets and be able to observe them floor to floor from real plans. This document elaborate on detailed information about the project.
The purpose of the Visual Asset Management System is to design a user friendly web page to design and manage the school assets from real plan of Cankaya University. The personnel can login to the system and be able to manage and observe assets easily. Also he can add new assets or update rooms. By this means the system provide a user friendly web page to the school.

### 1.2  Scope of the project
  The document contains a complete description of the design of the Visual Asset Management System. The System uses a database to keep information about all assets in Cankaya University in Microsoft SQL Server.  Our system will be run in Web. So we will develop the website using .Net framework and C# programming language.ASP .Net is used to produce interaction, data-driven web applications over the Internet [1].

### 1.3 Glossary

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/1.3%20Glossary%20sdd.png)

### 1.4 Overview of the Document
The remaining parts of the document contains 2 part. Architectural Design which includes explanations of all attributes of the project according to SRS document .Use Case Realizations which includes diagrams use cases and explanations about them.

### 2.1 Deployment Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/2.1%20Deployment%20diagram%20sdd.png)

###### Figure 1 Deployment Diagram

### 2.2 Architecture Design of Asset Management System

### 2.2.1 Web Application

### 2.2.1.1 Login Page

**Name:** Login Page


**Description:** When staff or admin enter their usernames and passwords and click the login button, system directs the form pages according to the type of user. These pages are Admin Page and Staff Page.

**Actor:** Staff, Admin.

**Precondition:** User must open the web site.

**Operations:** If valid username and password has typed, staff or admin can login. 

**Arguments:** Username and password.

**Returns:** If login fails gives an error message.

**Pre-condition:** Click the ‘Login’ button. 

**Post-condition:** Login is successful. 

**Exceptions:** If username or password is wrong, staff or admin cannot login and web page gives an error message.

**Basic Sequence:** 

1. User must register to system by admin if s/he doesn’t have an account. 
2. User shall login to the system by entering his/her username and password.  
3. System directs the form pages according to the type of user.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** High

### 2.2.1.2 Admin Page

**Name:** Admin Page

**Description:** There are some buttons named as register a staff, list of all assets, show assets, add an asset, update a floor, update user information, logout. By clicking these buttons, system directs the admin to form pages.

**Actor:** Admin

**Precondition:** Admin must be login.

**Operations:** Admin can reach other form pages with clicking buttons. 

**Arguments:** None 

**Returns:** None 

**Pre-condition:** Click the button. 

**Post-condition:** None 

**Exceptions:** If clicked form page does not exist, admin cannot reach that form pages, and web page gives an error message.

**Basic Sequence:**
1. Admin clicks the button. 
2. System directs the form pages according to the clicked button.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** High

### 2.2.1.3 Staff Page


**Name:** Staff Page

**Description:** There are some buttons named as list of all assets, show assets, update user information, logout. By clicking these buttons, system directs the staff to form pages.

**Actor:** Staff

**Precondition:** Staff must be login.

**Operations:** Staff can reach other form pages with clicking buttons. 

**Arguments:** None 

**Returns:** None 

**Pre-condition:** Click the button. 

**Post-condition:** None 

**Exceptions:** If clicked form page does not exist, staff cannot reach that form pages, and web page gives an error message.

**Basic Sequence:**

1. Staff clicks the button. 
2. System directs the form pages according to the clicked button.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** Low

### 2.2.1.4 Register a Staff


**Name:** Register a Staff Page

**Description:** There is one button and some text boxes. Admin enters the fields like name, surname, faculty, department, room, username and password. After finishing this, admin clicks the register button.

**Actor:** Admin

**Precondition:** None

**Operations:** Admin enter the fields then click the register button.

**Arguments:** Fields of registered staff.

**Returns:** None 

**Pre-condition:** Click the ‘Register a Staff’ page button. 

**Post-condition:** New staff registered successfully.

**Exceptions:** If staff has already existing or the fields are empty, web page gives an error message.

**Basic Sequence:** 

1. Admin enters the fields. 
2. Admin clicks the register button.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** Low

### 2.2.1.5 List of all Assets 

**Name:** List of all Assets Page

**Description:** There is a gridview to list all assets and their total quantities.

**Actor:** Staff and admin

**Precondition:** None

**Operations:** User can list all the assets and their total quantities.

**Arguments:** None 

**Returns:** List of all assets.

**Pre-condition:** Click the ‘List of all Assets’ page button. 

**Post-condition:** Assets listed successfully.

**Exceptions:** If database connection failed, web page gives an error message.

**Basic Sequence:** 
1.	User clicks the list of all assets button in the user form page.
2.	Page list the all the assets.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** Middle


### 2.2.1.6 Show Assets for Staff

**Name:** Show Assets Page

**Description:** There are three dropdown list and a gridview. All blocks, floors and rooms are listed in the dropdown lists. Staff choose the block, floor and room while seeing the plan of the chosen floor then, assets and their total quantities of the chosen room shown in the grid view.

**Actor:** Staff

**Precondition:** None

**Operations:** Staff can list the assets and their total quantities of the chosen room.

**Arguments:** None 

**Returns:** List of all assets in the chosen room.

**Pre-condition:** Click the ‘Show Assets’ page button. 

**Post-condition:** Assets shown successfully.

**Exceptions:** If database connection failed, web page gives an error message.

**Basic Sequence:** 
1.	Staff clicks the ‘Show Assets’ button in the staff form page.
2.	Choose a block, floor and room then web page shows all the assets of the room.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** Middle

### 2.2.1.7 Show Assets for Admin

**Name:** Show Assets Page

**Description:** There are three dropdown list and a gridview and beside the gridview there are two checkboxes. All blocks, floors and rooms listed in the dropdown lists. Admin choose the block, floor and room while seeing the plan of the chosen floor then, assets and their total quantities of the chosen room shown in the gridview. Beside the gridview there are checkboxes for update and delete an asset.

**Actor:** Admin

**Precondition:** None

**Operations:** Admin can list the assets and their total quantities and can update and delete an asset of the chosen room.

**Arguments:** None 

**Returns:** List of all assets in the chosen room.

**Pre-condition:** Click the ‘Show Assets’ page. 

**Post-condition:** Assets shown successfully.

**Exceptions:** If database connection failed, web page gives an error message

**Basic Sequence:** 
1.	Admin clicks the ‘Show Assets’ button in the admin form page.
2.	Admin choose a block, floor and room then web page shows all the assets of the room.
3.	Admin can update and delete an asset.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** High

### 2.2.1.8 Add an Asset

**Name:** Add an Assets Page

**Description:** There is a button, some text boxes and dropdown lists. Admin enters the fields like asset name, quantity and choose the block, floor and room in the dropdown lists. After finishing this, admin clicks the add button.

**Actor:** Admin

**Precondition:** None

**Operations:** Admin can add the asset to the chosen room.

**Arguments:** Information of asset. 

**Returns:** None

**Pre-condition:** Click the ‘Add Asset’ page. 

**Post-condition:** Asset added successfully.

**Exceptions:** If database connection failed or the fields are empty, web page gives an error message.

**Basic Sequence:** 
1.	Admin clicks the ‘Add Asset’ button in the admin form page.
2.	Admin choose a block, floor, room and field the information of asset.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** High

### 2.2.1.9 Update a Floor

**Name:** Update a Floor Page

**Description:** There is a button, three dropdown lists and file uploader. Admin choose the block, floor and upload new plan. After finishing this, admin clicks the update button.

**Actor:** Admin

**Precondition:** If the plan of the floor changed.

**Operations:** Admin can update a floor plan.

**Arguments:** None

**Returns:** None

**Pre-condition:** Click the ‘Update a Floor’ page. 

**Post-condition:** Floor updated successfully.

**Exceptions:** If database connection failed, web page gives an error message.

**Basic Sequence:** 
1.	Admin clicks the ‘Update a Floor’ button in the admin form page.
2.	Admin choose a block, floor and upload the new plan.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** Middle

### 2.2.1.10 Update User Information 

**Name:** Update User Information Page

**Description:** When staff or admin want to change their information like username, passwords and room then, clicks the update button. 

**Actor:** Staff, Admin.

**Precondition:** Admin or Staff shall be login.

**Operations:** User changed his/her information then click the update button.

**Arguments:** Fields for change.

**Returns:** None

**Pre-condition:** None

**Post-condition:** Updated successful. 

**Exceptions:** If database connection failed or the fields are empty, web page gives an error message.

**Basic Sequence:** 
1.	User enter the fields.
2.	User clicks the update button.

**Exception:** Internet and database connection can be fail.

**Post Conditions:** None 

**Priority:** Low

### 2.2.2 Database Design

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/2.2.2%20Database%20Design%20%20sdd%20.png)

###### Figure 2 Database Diagram of the Project


### 2.2.2.1	User Table
 User table holds the user’s information. Users has attributes such as, userID, name, surname, faculty, department, room, username, password, isactive, userTypeID. UserID is primary key of table. UserTypeID is the foreign key.

### 2.2.2.2 User Type
User type table keeps the information of user type. User type has attributes such as, userTypeID and userType. UserTypeID is primary key of table.

### 2.2.2.3 Asset Table
 Asset table holds the asset’s information. Asset has attributes such as assetID, assetTypeID, numofAssets, locationID. AssetID is the primary key of table. AssetTypeID, locationID are foreign keys.

### 2.2.2.4 Asset Type Table 
Asset type table holds the asset’s type information. Asset type has attributes such as, typeID, assetType and assetsBrandID. TypeID is the primary key of table. AssetsBrandID is foreign key.

### 2.2.2.5 Asset Brand Table
Asset brand table holds the asset’s brand information. It has attributes such as, assetsBrandID, brandName. BrandID is the primary key of table. 

### 2.2.2.6 Room Table
Room table holds the room information. It has attributes such as, roomID and roomName and isActive. RoomID is the primary key of table.

### 2.2.2.7 Floor table 
Floor table holds the floor information. It has attributes such as, floorID and floor. FloorID is the primary key of table.

### 2.2.2.8 Block Table
Block Table holds the block information. It has attributes such as, blockID and block. BlockID is the primary key of table.


### 2.2.2.9 Location Table
Location Table holds the location information of assets. It has attributes such as, locationID, blockID, floorID and roomID. LocationID is the primary key of table. BlockID, floorID and roomID are foreign keys.[2].

## 3. USE CASE REALIZATIONS

### 3.1 The Visual Asset Management System Block Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/3.1%20Block%20diagram%20sdd.png)

###### Figure 3 Use Case Diagram of the Project

### 3.2 Brief description of the block diagram
As we illustrated from the block diagram, there are 7 main components and their sub-components of the system. The main components are listed below:

### 3.2.1 Login Design
Login design provides to enter the website to make operations by their user type(Admin or staff).

### 3.2.2 Registration Design
Registration design provides to sign in attributes for staff. However , only admin can enter informations to register a staff.

### 3.2.3 Asset Operations Design
Asset operations provides Admin to make changes like adding or removing assets. It has 2 sub-components these are add an asset and remove an asset.

### 3.2.4 Show Operation Design
Show operation provides to observe assets from a specific floor or room to admin or staff.

### 3.2.5 Update Operations Design
Update operations provides to make changes about room plans or floor plans when a  

### 3.2.6 Choose Operations Design
Choose operations provides Admin and Staff to choose a specific floor or room.

### 3.2.7 List Operations Design
List operation has only one sub-component that provides a list of all assets for Admin and Staff.

## 4. References
[1].”Learn ASP .Net web application framework”.[Online].Available: https://www.tutorialspoint.com/asp.net/asp.net_tutorial.pdf [Accessed:21-May-2018].

[2].” Metrajlı Stok Kontrol”. [Online].Available: https://stokprogrami.files.wordpress.com/2017/03/final-report.pdf. [Accessed : 21-May-2018]







 
