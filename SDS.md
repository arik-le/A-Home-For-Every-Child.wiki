# SDS - Software Design Specification

## Introduction Document Goals
הגדרות של המסמך

This document specifies the formats in which we manage the system architecture. The purpose of this document is to organize the system diagrams, working on the charts assists in planning the various system components, interfaces and relations between them. Distribution departments – building the relations between the departments as simple as possible. Connections between the different layers - database, logic, users, GUI interface.

### Main Goals 
מה המטרות העיקריות שלנו בדף התיכון

* Preparation for clear implementation code.
* Assistance in division of implementation tasks between the team members.
* Assistance in analysis of the designs' correctness.
* Avoid coding cumbersome.
* Planning the system behavior to be organized and efficient.
* Emphasis on developments advised to be of thought preceding the implementation.

### Capabilities
 יכולות עסקיות וטכניות של האפליקציה - לפי סדר מלמעלה ללמטה למימוש במהלך עבודה על הפרויקט 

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
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

צריך לסדר 
## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

צריך לעשות 3 תרשימי יואמאל - תרשים מחלקות עם כרטיסי סיארסי , הפצה , וסדרה בזמן
### Deployment Diagrams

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

דעה שלי לגבי מחלקות שצריך בתרשים מחלקות...
my opinion of classes for class diagrams:Child-Care Facilty,Kid,User(with different Clearences),Admin Managements,Report,Statistic's Report(create function) ....

### Behaviour : Sequence and/or State Diagrams
עשיתי 2 תרשימי סדרה בזמן על שתי פונקציות עיקריות באפליקציה שלנו שזה למלא דו"ח ולהפיק דו"ח סטטיסטי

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
![Statistic report](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/Generate%20a%20statistical%20report.jpg)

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


#### Risk Management

|   | Risk  |  Type | Might cause | Treatment |  Probability | Severity | Results |
|---|---|---|---|---|---|---|---|
| 1 |  Web-app display good at all mobile platform | development  |  Unhappy customers,fail to accomplish our target to help children at risk ,  | get recommendations of the lecturers, agree on specific group of platforms | 3 | 5 | 15 |
| 2 | Database will not satisfy expectations and will work slow | Enviroment | people won't use the app | check as soon as possible database speed |2|3|6|
| 3 | Enviroment |maintence of the application will require more resources | database will be not enough to store data | clear data that is not relevant after A period of time. |3|3|9|



#### Security
User authentication system will be on the application to prevent unknown person enter,
besides the Firebase security system that should keep the data safe. 

### Initial Test Plan (optional)

### Wireframes