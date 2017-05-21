## Table of Contents
***
* [Iteration Goals](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#iteration-goals)
   - [Initial Design](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#initial-design)
   - [Funcionality](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#add-the-functionality-of)
* [Team Roles](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#team-roles)
* [Task Management](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#task-management)
* [Total Estimation](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#total-estimation)
* [Screen Shots](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#screen-shots)
* [Documantion](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#documentation)
* [CRC Cards](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-%26-DB-Connection/_edit#crc-cards)
* [Points summary](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#points-summary)
* [Code review](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-%26-DB-Connection/_edit#code-review)
* [Retrospective](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#retrospective)
* [Testing](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#testing)
* [Next Iteration](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#next-iter2-future-x-planning)


***
### Iteration Goals 
***
so far we work on this user stories:
- US1 Administrator will be able to log in into the system.
- US2 Administrator will be able to add user to system.
- US9 parent-teacher wiil be able to log in into the system.

#### Initial Design

* App Login Page
* App Home page- parent/teacher
* General Nav-Bar for all User types
* App Massages Section (optional)

#### Add the Functionality of:

* Web user Authentication - the login page.
* Home page button's configurations.
* Create user-Objects.
* Connect The Db to the app's Data.
* Initial uploding objects and data to Firebase DB.
* Initial fetching of objects from the Firebase DB .


### Team Roles
***
- [royok17](https://github.com/royok17) - The representative of the team who always in contact with the organization and also responsibilty to manage the schedule time of the development.
- [gaiMaimoni](https://github.com/gaiMaimoni) - The "brain behind the scene" responsibilty of building the complexity algurithms in the system. 
- [arik-le](https://github.com/arik-le) - The project's safety officer - responsible for checking the performance of the tasks according to the schedule and performing the tests of the system.
- [michael-ga](https://github.com/michael-ga) - The team's design artist - responsible for everything related to the app design ,responsible also for building the application according to user convenience.

### Task Management
***
links to [issues](https://github.com/arik-le/A-Home-For-Every-Child/projects/1) and [Project Board](https://github.com/arik-le/A-Home-For-Every-Child/projects/1)

### Total Estimation
***
Until 14.5.17

### Screen shots
***
#### before:
![Iter1](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/%D7%9C%D7%9B%D7%99%D7%93%D7%942.PNG)
#### after:
![Iter1](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/iter1%20-%20after%20SS.jpg)

### Documentation
***
* [ZFR](https://github.com/arik-le/A-Home-For-Every-Child/wiki/iter0-zfr)
* [Prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype)
* [SDS](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds)

### CRC Cards 
***

in this iteration we will focus on User and Admin CRC Cards.
you can see the cards in this [Link](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#crc-cards--class-diagrams).
### Points Summary
***
* Add an login page - 10 points
* Deploy initial admin's setting page with basic working functionalities - 20 points
* Creating basic database tree - 20 points
* Save manually users on database - 10 points
* Setting up the development environment - 10 points

Total : 70 points
### Code review
***
During Iteration 1 we encountered a number of small problems such as: designing the login page, building the navbar, building the categories for each function in the system, and more ... because we are a team that usually work together, each one helped to each other in this problems.

I want to share with you a serious problem that i had at the beginning of development and this inability to synchronize our system with the firebase databse. after hours of sitting on the code I tried even use the site stackoverflow and finally, **arik-le** found a good solution to the problem.
In this [issue](https://github.com/arik-le/A-Home-For-Every-Child/issues/50) you can see the problem sharing and the solution to it.

Author by: royok17

### Testing
***
#### Scenario for testing.
- US1 Administrator will be able to log in into the system.
  * create administrator user in the system.
  * add administrator user to database.
  * user autentication with database. 
- US2 Administrator will be able to add user to system
  * check that administrator user could be able to create another user.
  * check that administrator user could be able to add created user to database.
- US9 parent-teacher wiil be able to log in into the system.
  * add parent/teacher user to database.
  * parent/teacher user autentication with database.
  * Restrict permissions to parent/teacher user according to organization requirements.

all this scenrios are checked an verified.

### Retrospective
***
you can see our devolopment at this moment in this [Link](https://bilyisr-242e7.firebaseapp.com/)

## Next [Iter2-Future X](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2---Future-X) Planning
***
### In the next iteration we will work on: 

#### Design

* Guide/Social-Worker Home page
* Guide/Social-Worker Massages Section.
* Pesonal Massages box.
* General Massages box.

#### Functionalty

* Send Massage to User
* Recive Massage from User
* Show all Massages per User

