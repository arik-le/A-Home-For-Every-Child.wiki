## Table of Contents
***
* [Iteration Goals](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#iteration-goals)
   - [Initial Design](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#initial-design)
   - [Funcionality](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#add-the-functionality-of)
* [Team Roles](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#team-roles)
* [Task Management](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#task-management)
* [Total Estimation](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#total-estimation)
* [Screen Shots](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#screen-shots)
* [Documantion](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#documentation)
* [CRC Cards](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects/_edit#crc-cards)
* [Points summary](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#points-summary)
* [Code review](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects/_edit#code-review)
* [Retrospective](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#retrospective)
* [Testing](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#testing)
* [Client Feedback](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#feedback-from-client)
* [Next Iteration](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#next-iter2-future-x-planning)
***
### Iteration Goals 

we will put relevent to this user stories:
- US5 Administrator will be able to add/remove a club house.
- US6 Administrator will be able to edit user/club house.
- US7 Administrator will be able to change user permissions.
- US11 parent/teacher will be able to read personal messages.
- US14 guide will be able to send personal messages to parents.

#### Design

* Adminstrator  Home page
* Adminstrator Massages Section.
* Pesonal Massages box.
* General Massages box.
* App Management page.

#### Functionalty

* Send Massage to User
* Recive Massage from User
* Show all Massages per User
* Add User
* Add Clubhouse

***
### Team Roles

- [royok17](https://github.com/royok17) - The representative of the team who always in contact with the organization and also responsibilty to manage the schedule time of the development.
- [gaiMaimoni](https://github.com/gaiMaimoni) - The "brain behind the scene" responsibilty of building the complexity algurithms in the system. 
- [arik-le](https://github.com/arik-le) - The project's safety officer - responsible for checking the performance of the tasks according to the schedule and performing the tests of the system.
- [michael-ga](https://github.com/michael-ga) - The team's design artist - responsible for everything related to the app design ,responsible also for building the application according to user convenience.
***
### Task Management

links to [issues](https://github.com/arik-le/A-Home-For-Every-Child/projects/1) and [Project Board](https://github.com/arik-le/A-Home-For-Every-Child/projects/1)
***
### Total Estimation

Until 28.5.17
***
### Screen shots

#### before:
![Iter2](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/iter2.png)
#### after:
![Iter2](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/iter2%20after.png)
***
### Documentation

* [MVP](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection)
* [ZFR](https://github.com/arik-le/A-Home-For-Every-Child/wiki/iter0-zfr)
* [Prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype)
* [SDS](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds)
***
### CRC Cards 

in this iteration we will focus on User and Admin CRC Cards.
you can see the cards in this [Link](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#crc-cards--class-diagrams).
***
### Points Summary

* Add an Message section - 10 points
* Deploy initial admin's fucionality for adding user and clubhouse - 20 points
* Creating Users and Clubhouse tree - 20 points
* Save manually clubhouse and their data on database - 10 points
* Setting up the main page environment - 10 points

Total : 70 points
***
### Code review

During Iteration 2 we encountered a number of small problems such as: designing the login page, building the navbar, building the categories for each function in the system, and more ... because we are a team that usually work together, each one helped to each other in this problems.

I want to share with you a serious problem that i had at the beginning of development and this inability to synchronize our system with the firebase databse. after hours of sitting on the code I tried even use the site stackoverflow and finally, **arik-le** found a good solution to the problem.
In this [issue](https://github.com/arik-le/A-Home-For-Every-Child/issues/50) you can see the problem sharing and the solution to it.

Author by: royok17
***
### Testing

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
***
### Retrospective
you can see our devolopment at this moment in this [Link](https://bilyisr-242e7.firebaseapp.com/)

### planing VS Execution
1. user autentication

we have done setting all login functionality and commited validation with the DB before login,
so that every user will be able to log in into the system successfully, include create user by administrator functioanlity.

2. Initial Design

* App Login Page - DONE
* App Home page- parent/teacher:
  main structure and components addedd - visality might be improved later.
* General Nav-Bar for all User types - DONE
* App Messages Section (optional) - 
page structure and basic design adn read messages from DB was added.

3. Functionality 

* Home page button's configurations.
* Create user-Objects -DONE.
* Connect The Db to the app's Data - DONE.
* Initial uploding objects and data to Firebase DB - DONE. 
* Initial fetching of objects from the Firebase DB 
DONE - we have learned to work with the live database and to push and pull objects correctly.
that is the base we need to work and supply every functionality regarded to the DB.

4. nothing to compare with recent iteration (iteration 0)


#### what was working well
1. accomplish the  functionality of all what we have planned.
2. make A good base for our application that will help next iterations.
3. figure the best practice to work with the DB as early as possible.

#### what we need to improve
1. work more on the design and visuality during our coding to prevent duplicate work on next iterations
2. communicate and work division - at first we struggled with our to divide our work and be syncronized
but we found our best way to get over this and at the end of the iteration we started to work great togeder.

***

### Feedback from client
Hello to our programmers, we are very pleased to hear that you are continuing to develop the application and we greatly appreciate your investment in this project. We have seen your prototype and future planning and we think that we are in the same Thoughts and that you really succeed to see what we're looking for.We look forward to hear about further  advancements.
Best Riggards A-Home-For-Every-Child in Israel.
- received in 10.5.17

## Next [Iter3-Future Y](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter3---Advance-programing-on-users-types) Planning

### In the next iteration we will work on: 

#### Design

* edit User page
* edit clubHouse page.
* General messages section.
* Home page dynamic adding and edit.

#### Functionalty

* delete post from home page
* delete/edit user
* delete/edit club house
* dividing the app for users types




