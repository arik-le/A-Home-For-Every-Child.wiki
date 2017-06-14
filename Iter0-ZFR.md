# Iteration 0 - Zero Feature Release

## Iteration Goals

In this iteration we begin to build the infrastructure of our application development. This will be expressed by focusing on a number of topics of development.
- The first being to recognize our development environment, which is angular 2.0, a new language that unfamiliar to us, and we will need to learn it from the beginning.
- The second issue is will be to prepare the necessary documents with which we will work during the project.
After our meeting with representatives of the organization we built an SRS requirements document and we also built an SDS architecture document.
- The third issue in this iteration is to devide team roles,create task mangment tools to make a user stories, preparing the user manual and the development menual decomantions, create the prototype of the system and visualize the interface in each of the parameters in our application by the requirements of the organization and To elaborate on the others iterations.
- Finally, we will begin preparing the infrastructure for iteration 1.

## Team Roles
- [royok17](https://github.com/royok17) - The representative of the team who always in contact with the organization and also responsibilty to manage the schedule time of the development.
- [gaiMaimoni](https://github.com/gaiMaimoni) - The "brain behind the scene" responsibilty of building the complexity algurithms in the system. 
- [arik-le](https://github.com/arik-le) - The project's safety officer - responsible for checking the performance of the tasks according to the schedule and performing the tests of the system.
- [michael-ga](https://github.com/michael-ga) - The team's design artist - responsible for everything related to the app design ,responsible also for building the application according to user convenience.

## Next Iterations

#### Iteration 1:
In this iteration, we will start building the system's main page, which is the user's login page to the system, which will require another task for us to start working on client-server programming. We will also start building the main screen of the application after connecting each of our types of users: home page for parents / teachers, home page for guides/ social workers and home page for the administrator.

#### Iteration 2:
In iteration 2 we will continue to build the main screen after users login to the app. we begin to building all objects that we need for the system and connect between them as needed - in order to do so we have to get all the necessary forms from the organization and start building the appropriate hierarchy for the system. In addition, we will begin by creating a minimal design that will serve as a basis for building the general design of the system in the following itrations.
Finally we begin by recognizing the work with database of firebase.

#### Iteration 3:
We will start with the first construction of the secondary pages in the application, for example: building a page sending messages to the parent, creating a page displaying forms for the instructor, constructing a page adding and editing the manager's users, etc.
We will also start to build the algorithms and functions which we will be involved in the development of the system.  Finally, after studying in the previous iteration about firebase database, we will begin building the application's database.


#### Iteration 4:
Although this is the last iteration we have still a lot of work ahead of us. Of course, we will have to finish everything we did not finish with the previous iterations, and after that we will have to invest in designing that our application will be beautiful and convenient for its users. In addition, if there is time left, we will review additional requirements of the organization in order to get improve our application. Just before we finish, we will begin a comprehensive series of tests on the entire application in order to upload it with a little number of problems as possible.
Finally we uploaded the app to the server and everyone is tired but satisfied :)

## Task Management
- [Main Task Board](https://github.com/arik-le/A-Home-For-Every-Child/projects/1)
- [issues-Product Backlog](https://github.com/arik-le/A-Home-For-Every-Child/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3Abacklog%20)
- [issues-Bug Report](https://github.com/arik-le/A-Home-For-Every-Child/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3Abug)



#### Total Estimation
25/04/17
#### Screen shot of Task Board 
![teskboard](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/prototype/main%20task%20board.JPG)

### User stories
- US1 Administrator will be able to log in into the system.
- US2 Administrator will be able to add user to system.
- US3 Administrator will be able to remove user from system.
- US4 Administrator will be able to reset password to user.
- US5 Administrator will be able to add/remove a club house.
- US6 Administrator will be able to edit user/club house.
- US7 Administrator will be able to change user permissions.
- US8 Administrator will be able to delete messages.

- US9 parent/teacher will be able to log in into the system.
- US10 parent will be able to watch new messages about his child's clubhouse.
- US11 parent/teacher will be able to read personal messages.
- US12 parent will be able to send feedback form about his child to the organization team.

- US13 guide will be able to update child profile.
- US14 guide will be able to send personal messages to parents.
- US15 guide will be able to send general messages to parents.
- US16 guide will be able to post general messages about every child in his club house.

## Documentation
- [SRS-documantion](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Software-Requirement-Specification)
- [SDS-documantion](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds)
- [User manual](https://github.com/arik-le/A-Home-For-Every-Child/wiki/User-Manual)
- [Developer manual](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Developer-Manual)

## Meeting Summaries
Date 05/04/17

During our last meeting with the organization, we showed our SRS document and system prototype based on the first meeting we had. we discussed about the requirements and we decided together to focus on the mobile application only, instead of PC web Application. in addition we decided to not refer to the statistics and less focus in organization reports system. we focus on mobile application communication between parents and staff members of the Organization and social workers.

Summary: main application concept changed, due to change of the requirements.

## Retrospective
Here is a prototype of our system. Our system is built into three types of system users:
 - #### Administrator:
The number of admin users will be at least one and at most 4. these users will be the people that responsiblity for all the child care facilities in the organization that they has a daily contact with each of them. Administrators will have the widest access to the system compared to other users. For example, the administrator is the only one who can add users, admin can create new child care facilities in addition and look at all the general messages of all the child care facilities in the organization.
there is a link to the prototype of the administrator pages: [administrator-prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype/administrator) 
 - #### guide:
In comparison to administrator users, the number of guide users will range from 20-30 (there are about 15 clubs in the entire organization and each club has 1-2 guides). Guides have the option to send general messages to parents/teachers user and to see the forms that parents/teachers user have sent.
there is a link to the prototype of the guide pages: [guide-prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype/guides)
 - #### parent/teacher:
This type of user has the largest number in our system. The number of users will be around 50-200 and maybe more (depending on the number of parents and teachers who really want to communicate through this application). These users will have the ability to see the children's experiences in the child care facility activities. as well they could send/receive general messages and personal messages from the guides and managers and they have the ability to submit forms and sharing the stuff of the child care facility.
there is a link to the prototype of the parent/teacher pages: [parent/teacher -prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype/parent-teacher)

### For now there is a [Link](https://bilyisr-242e7.firebaseapp.com/) to website(only login page).
     
## Next [Iter1-Basic Design & DB Connection](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection) Planning

on the next iteration we will accomplish the next tasks:
1. create log-in page screen.
2. create parents/teachers  home page screen.
3. create guides/ social workers  home page screen.
4. create administrator  home page screen.

