  ![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/cankaya.png)


# Visual Asset Management System


# Software Requirements  Specification



Merve ŞANLI 201411057

Muhammed TURGUT 201611691

İrem YAVUZ 201411067

5/5/2018


![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/contents.png)

## 1. INTRODUCTION

The introduction of the Visual Asset Management System provides an overview, purpose and scope of the project ,a glossary and references.

### 1.1 Purpose

   The purpose of this document is describing The Visual Asset Management System for Cankaya University.This system aims to manage school assets and observe these from  floor to floor on the web somehow more easily and user friendly.This document elaborate on detailed information about the project.In addition the SRS document explains how users interact with the system  for understanding the system clearly.The detailed requirements of the Visual Asset Management System are provided in this document.

### 1.2 Scope

   The Visual Asset Management System is developed to provide asset information and asset management visually as floor to floor with real plans of Çankaya University to the users and administrator. In this way, the admin can manage and maintain asset of Çankaya University while seeing the whole plans of floors more smoothly. The Visual Asset Management System has the following characteristics.

1.	Management of asset components of present and acquisition that disposal including desktop, laptop, printer, telephone, LAN and WLAN electronics (modem, router, server), paper, projection, projection remote control ,projection screen, instructor desk, student desk, coffee table, instructor seat, student seat, white board, panel, coat hanger, bookcase, cabinet, curtain, table, bin.
2.	Assets availability.
3.	Asset current location.
4.	Current assets user.
5.	Authenticate the user/administration.
6.	Administration can generate a unique id for every asset.
7.	Administrator adds details of the new asset into the database, remove details of the asset that are obsolete from the database.
8.	Administrator add new user to the system.
9.	User can report his needs to the administrator [1].

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/1.3%20Glossary.png)

### 1.4 References
   [1]. “IT Asset Management for University of Limerick”,Nov 17,2014. [Online].Available: https://www.slideshare.net/ShivKoppad/it-asset-management-system-for-ulsoftware-engineering-51090064 [Accessed: 5 May 2018].

### 1.5 Overview of the Document
   The next parts of the document includes functionalities of the Visual Asset Management System. The document broadly defined the user characteristics and the development methodology which we are gonna use for the project and why are we using it.Also the next chapter the document provides a Requirement Specification for software developers and includes detailed functional and non functional requirements.

## 2. Overall Description
### 2.1 Development Methodology
For developing the project, we have planned to use, Agile Software Development Methodology shortly Agile that means adapt quickly to change. Agile starts with Agile Manifesto in 2001. Before it announced, software delivery was too slow that it has a name "application delivery lag”. Agile Manifesto was published to follow new principles to overcome this slowness. Major principle of manifesto is satisfy the customer, early and continuous delivery of software and welcome changing requirements, even late in development. Since developers do continuous delivery customer can see the how the Agile Software Development is a lightweight software engineering framework that use iterative development in the project. We decided to use Agile since it can be easily and fast adaptable to changes during the project development[1,2].

### 2.2 User Characteristic 
#### 2.2.1. Staff
#### 2.2.1.1. Staff must be an employee of Cankaya University.
#### 2.2.1.2. Staff must read and understand Turkish language due to Visual Asset Management System language is Turkish. 
#### 2.2.1.3. Staff must have knowledge of the Visual Asset Management System.

#### 2.2.2.  Admin
#### 2.2.2.1. Admin must be an employee of Cankaya University.
#### 2.2.2.2. Admin must  read and understand Turkish language due to Asset Management System language is Turkish. 
#### 2.2.2.3. Admin must know how to use a computer. 
#### 2.2.2.4. Admin must have knowledge of the Visual Asset Management System.

## 3. REQUIREMENTS  SPECIFICATIONS
### 3.1 External Interface Requirements
### 3.1.1. User interfaces
The user interface will be worked Google Chrome, Mozilla Firefox, Internet Explorer, Opera on Windows.
### 3.1.2. Software interfaces
The system requires an  internet connection. Asset Management System requires register, user name, password.
### 3.1.3. Hardware interfaces
There is no need external hardware  requirements.
### 3.1.4. Communications interfaces
The system requires web browsers.( Google Chrome, Mozilla Firefox, Internet Explorer, Opera, etc.)

### 3.2 Functional Requirements
### 3.2.1 Login Page Use Case
### Use Case:

• Login as Admin

• Login as Staff

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/login%20page%20use%20case.png)

1. A guest shall not start the system without Login.

2. Admin and staff shall login to the system using their password.

### 3.2.2 Admin Menu Use Case

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/3.2.2%20Admin%20men%C3%BC%20use%20case.png)

1. Only admin shall register a staff , make changes asset in the room. and update a floor.

### 3.2.3 Staff Menu Use Case 

![](https://github.com/CankayaUniversity/ceng-407-408-project-visual-asset-management/blob/master/src/images/3.2.3%20Staff%20Menu%20Use%20Case.png)

Staff shall not make change any assets in any classroom only can see where the item at.
Staff can request a list of all assets.

### 3.3 Performance Requirement

Asset management system does not need extensive system requirements. Computers in today's technology will suffice. For instance;

1. CPU: 2 GHZ
2. GPU: 1 GB RAM
3. RAM: 2 GB
4. Operating System: Windows XP, Windows 7, Windows 8, Windows 10

### 3.4 Software System Attributes

### 3.4.1. Portability
* The Visual Asset Management System can usable in pc devices.
### 3.4.2. Performance
* Relational database should be used. Because, it has more performance.
* Staff, admin, and developer should connect less than 2 sec.
* Building and floor lists should appear less than 2 sec.
* The forms should create less than 5 sec.
* Objects, which are not seen by staff and admin, should not be rendered unless the staff and admin sees the object.
### 3.4.3 Usability
* System can be used by a lot of companies and schools which have different quality and peoples thanks to easy to access all forms and usage.
### 3.4.4 Adaptability
* System should send information if any error occurs.
* Weekly or monthly back-up should be taken.
### 3.4.5 Scability
* System can be used by multiple users.
### 3.4.6 Security
* Staff, admin, and developer usernames should not be the same.
* Staff, admin, and developer passwords should contain numbers and characters with at least 6 characters long.
* If the user does not take any process in the system within half an hour, due to timeout the user should login again.
### 3.5 Safety Requirement
Database update times should be recorded according to defined time periods. Access to the system must be recorded by all personnel and the administrator. Database connection should always controlled.

## 4.References
[1] “History: The Agile Manifesto”, agilemanifesto.org, 2018. [Online]. Available: http://agilemanifesto.org/history.html. [Accessed: 05-05-2018].

[2] “Manifesto for Agile Software Development”, agilemanifesto.org, 2018. [Online]. Available: http://agilemanifesto.org/history.html. [Accessed: 05-05-2018].


