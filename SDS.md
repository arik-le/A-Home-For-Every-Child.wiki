# SDS - Software Design Specification


### Main Goals 

* Preparation for clear implementation code.
* Assistance in division of implementation tasks between the team members.
* Assistance in analysis of the designs' correctness.
* Avoid coding cumbersome.
* Planning the system behavior to be organized and efficient.
* Emphasis on developments advised to be of thought preceding the implementation.

## Introduction Document Goals

This document specifies the formats in which we manage the system architecture. 
The purpose of this document is to organize the system diagrams, working on the charts assists in planning the various system components, interfaces and relations between them. Distribution departments – building the relations between the departments as simple as possible. Connections between the different layers - database, logic, users, GUI interface.


### Table of contents

[1.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#capabilities) Capabilities - Description of the application capabilities and the functionality it will provide.

[2.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#related-documentation) Related Documentation - Links to related documents.

[3.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#uml-modeling) UML Modeling - Description of the application structure using visual diagrams to show it's structure look show how the functionality will work and explain how the application will be deployed.
CRC CARDS - describing the application structure.
Sequence Diagram - demonstrates some of the functionality.
Deployment diagram - explains how the application will be deployed.

[4.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#persistence) Persistence - describes how we will store the application data.

[5.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#non-functional-requirements) Non-functional Requirements - describe non functional requirements we are referring to during the application writing.

[6.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#risk-management) Risk management - Risk management table describe the potential risks and A suggestion how to prevent or minimize them.

[7.](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#security) Security - description of the security level that our application will provide.


---

### Capabilities

|      | **Capability**  | **Capability Description** | **Risk Level** |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1| Fill Report | the user will fill an information report about a specific kid for documention of child care treatment | Critical |
|2| Manufacture Statistic Report | the user (manager) will want to manufacture a statistic report of all kids in different criteria | Critical |
|3| Show Information  | show updated information about a specific kid or a specific facility | Critical |
|4| Administator managements | the manager will want to manage the child care facilites or to manage users which are authorized use the sites   | Critical |
|5| Login to the site   | the user will want to login to make operations  | Critical |
|6| Logout from the site   | the user will want to log out for better security of his account (like login from public computers) | Medium |
|7| Access the app by web | using windows Azure the app will be accesseble by web | Critical |
|8| Distribution | distribute by firebase console | Critical |
|9| Fill Report (mobile)  | the parent/teacher will wan't the fill a report on their kids for passing the information to the staff | Low|
|10| About  | information and guide how to use the site | Low|

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[User manual]]
- [[SDS Review Summary]]
- [SRS](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Software-Requirement-Specification)

## UML Modeling

### Deployment Diagrams
in the diagram below we can see all the interfaces and the hardware that we need for application deployment.
users will use the application from their mobile devices. all the data will be stored in firebase database.
our application system revolves around the firebase like we can see it in the diagram below.
![Deployment Diagrams](https://image.slidesharecdn.com/firebasegamingevent-160306224520/95/gcp-gaming-2016-seoul-korea-firebase-22-638.jpg?cb=1457306306)

### CRC Cards & Class Diagrams

#### Child

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Knows it's name  | |
| knows flowing data updated by guides/parents|  |
| knows important messages sent to it  |  |
| shows flowing data updated by guides/parents|  |
| shows important messages sent to it  |  |
| shows it's filled forms | Forms |

#### User

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows it's user name||
| knows it's password ||
| knows it's type and permission   |  |
| Computes Authentication for user by username | Database |

#### ParentUser

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows it's user properties | User |
| view  Child context  | Child |
| fill up a form | Forms,Child |
| upload updates about A child   | Child |

#### StaffUser

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows it's user properties | User |
| send important messages  | Child |
| upload updates about A child   | Child |

#### Admin

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows it's user properties | User |
| Add/Remove users to system   | users |
| Add/Remove Moadonit to system| Moadonit |
| Add/Remove Children to system| Child |
| Change user properties | Users |
| Reset password for users | Users |

#### Moadonit

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows it's name ||
| knows it's location ||
| knows it's staff users ||
| knows it's Children list | Child|
| view children's list   | Child |

#### Form

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows it's question list |  |
| get Input from parent ||
| validate input received||
| add form to database | Child,Database|

### class Diagram
![](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/%E2%80%8F%E2%80%8F%D7%9C%D7%9B%D7%99%D7%93%D7%94.JPG)

### Behaviour : Sequence and/or State Diagrams

**Fill Report Diagram** 
![Fill Report](http://i.imgur.com/Lumu7ZQ.jpg)
Timeline:
* send Login request to the server - authentication.
* user loged in - view home page.
* user select child to fill the report .
* the server go to database and take the object of this child.
* the database return the object child to server.
* the server show "report page" for this child to user.
* user make request to the server to fill report on child.
* the server checked if all the field(that the user has to fill) are filled.
* incase fields are not filled correctly -  server send to user message to fill again
* incase all fields are filled correctly -  server go to report class to create new report
* add report to child reports list
* child context update in database
* database to server that "report added"
* server send message to user "report added"

**Generate a Statistic Report of Manager**
![Statistic report](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/Generate%20a%20statistical%20report.jpg)

Timeline:
* Login to the site - authentication.
* The user selecting -Generate Statistic Report.
* The user select criteria from those he want to preduce a report(values,events,charactors,facilites and more).
* The user press the button to apply the report.
* the app fetch the desireble data from the db.
* the db return the data to the app system.
* a report is being generated.
* the report is being showen to the user.
* the user is log out.

### Persistence
System data and application context will be stored as A firebase project 
on Firebase database, using Json objects on the system. 


### Non-functional Requirements
* database transactions will not take too much time.
* Easy to use API and force using minimal set of clicks for every action.
* The application view should be good looking and attractive for the users.  
* System login time will be no more than 2 seconds.
* only up to 20 General messages will be stored on database, personal messages will be removed only by the user.


### Documention
* always attach proper comments and add explanations on the code itself
* add commits with git on every significant change made ,
* use issues and task board to follow our progress and remains tasks.


#### Risk Management

|   | Risk  |  Type | Might cause | Treatment |  Probability | Severity | Results |
|---|---|---|---|---|---|---|---|
| 1 |  Web-App display good at all mobile platform | development  |  Unhappy customers,fail to accomplish our target to help children at risk ,  | get recommendations of the lecturers, agree on specific group of platforms | 2 | 2 | 4 |
| 2 | Database will not satisfy expectations and will work slow | Environment | people won't use the App | check as soon as possible database speed | 2 | 3 | 6 |
| 3 | maintenance of the application will require more resources | Environment | database will be not enough to store data | clear data that is not relevant after A period of time. | 1 | 3 | 3 |
| 4 | Understanding working with Angular will take to much time | Development | project might not be done on time or less functionality will be provided| make an effort on the first iteration to this purpose and to determine if instead to use Android studio. | 2 | 3 | 6 |
| 5 |  working with Firebase DB can be not comfortable and  | Development | exceed from the application schedule |check alternative DB | 1 | 2 | 2 |
| 6 | security won't be up to the appropriate standards | Technological | user's personal data will be exposed  | advice the organization to provide A better security for the application with an outside company | 2 | 3 | 6 |
| 7 | one of the team members might quit from the team | Personal | exceed from the application schedule | plan how to catch up with the schedule with 3 programmers.| 1 | 3 | 3 |
| 8 | the application will not be as good as the organization expected | Technological | the application will be not used by the organization, programmers and organization member won't be satisfied | make an appointments with the organization agent as much as possible and represent current progress and get feedback|  | 2 | 2 | 4 |
| 9 | paperwork and documention will cost too much time and affect the time left for programming | Organization | exceed from schedule | split the job between members and allocate time for programming |1|2|2|


#### Security
User authentication system will be on the application to prevent unknown person enter,
besides the Firebase security system that should keep the data safe. 