# SDS - Software Design Specification

## Introduction Document Goals
הגדרות של המסמך
This document specifies the formats in which we manage the system architecture. The purpose of this document is to organize the system diagrams, working on the charts assists in planning the various system components, interfaces and relations between them. Distribution departments – building the relations between the departments as simple as possible. Connections between the different layers - database, logic, users, GUI interface.

### Main Goals 
* Preparation for clear implementation code.
* Assistance in division of implementation tasks between the team members.
* Assistance in analysis of the designs' correctness.
* Avoid coding cumbersome.
* Planning the system behavior to be organized and efficient.
* Emphasis on developments advised to be of thought preceding the implementation.
מה המטרות העיקריות שלנו בדף התיכון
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
|11| Password recovery  | the user will be able to recover and change password using Email | Low|
 יכולות עסקיות וטכניות של האפליקציה - לפי סדר מלמעלה ללמטה למימוש במהלך עבודה על הפרויקט 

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
דעה שלי לגבי מחלקות שצריך בתרשים מחלקות...
my opinion of classes for class diagrams:Child-Care Facilty,Kid,User(with different Clearences),Admin Managements,Report,Statistic's Report(create function) ....

### Behaviour : Sequence and/or State Diagrams
**Fill Report Diagram** 
![Fill Report](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/Fill%20report.jpg)

**Generate a Statistic Report of Manager**
![Statistic report](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/Generate%20a%20statistical%20report.jpg)

עשיתי 2 תרשימי סדרה בזמן על שתי פונקציות עיקריות באפליקציה שלנו שזה למלא דו"ח ולהפיק דו"ח סטטיסטי
### Persistence

### Non-functional Requirements

#### Security

### Initial Test Plan (optional)

### Wireframes