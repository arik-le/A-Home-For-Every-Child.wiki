## Table of Contents
***
* [Iteration Goals](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#iteration-goals)
   - [Initial Design](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#design)
   - [Funcionality](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#functionalty)
* [Team Roles](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#team-roles)
* [Task Management](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#task-management)
* [Total Estimation](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#total-estimation)
* [Screen Shots](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#screen-shots)
* [Documantion](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#documentation)
* [CRC Cards](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#crc-cards)
* [Points summary](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#points-summary)
* [Code review](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#code-review)
* [Retrospective](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#retrospective)
* [Lecture Implemention](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#lecture-implementation)
* [Testing](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#testing)
* [Client Feedback](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#feedback-from-client)
* [Deployment](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#deployment)
* [Process & Methods and Tools](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#process-methods--tools)
* [Risk Treatment](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#risks-treatment)
* [Next Iteration](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#next-iter3-future-y-planning)
***
## Iteration Goals 
This iteration is very importent - our main goals is to design the main app functions , also to connect objects to the firebase DB - our objects that will make trees in the DB - users,clubhouses.

we will put relevent to this user stories:
- US5 Administrator will be able to add/remove a club house.
- US6 Administrator will be able to edit user/club house.
- US7 Administrator will be able to change user permissions.
- US11 parent/teacher will be able to read personal messages.
- US14 guide will be able to send personal messages to parents.

#### Design

* Adminstrator Home page
* Adminstrator Massages Section.
* Pesonal Massages box.
* General Massages box.

#### Functionalty

* Send Massage to User
* Recive Massage from User
* Show all Massages per User
* Add User
* Add Clubhouse

***
## Team Roles

- [royok17](https://github.com/royok17) - The representative of the team who always in contact with the organization and also responsibilty to manage the schedule time of the development.
- [gaiMaimoni](https://github.com/gaiMaimoni) - The "brain behind the scene" responsibilty of building the complexity algurithms in the system. 
- [arik-le](https://github.com/arik-le) - The project's safety officer - responsible for checking the performance of the tasks according to the schedule and performing the tests of the system.
- [michael-ga](https://github.com/michael-ga) - The team's design artist - responsible for everything related to the app design ,responsible also for building the application according to user convenience.
***
## Task Management

links to [issues](https://github.com/arik-le/A-Home-For-Every-Child/projects/1) and [Project Board](https://github.com/arik-le/A-Home-For-Every-Child/projects/1)
***
## Total Estimation
2 weeks
Until 28.5.17
***
## Screen shots

#### before:
![Iter2](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/iter2.png)
#### after:
![Iter2](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/iter2%20after.png)
***
## Documentation

* [MVP](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection)
* [ZFR](https://github.com/arik-le/A-Home-For-Every-Child/wiki/iter0-zfr)
* [Prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype)
* [SDS](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds)
***
## CRC Cards 

in this iteration we will focus on User and Admin CRC Cards.
you can see the cards in this [Link](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#crc-cards--class-diagrams).
***
## Points Summary

* Add an Message section - 10 points
* Deploy initial admin's fucionality for adding user and clubhouse - 20 points
* Creating Users and Clubhouse tree - 20 points
* Save manually clubhouse and their data on database - 10 points
* Setting up the main page environment - 10 points

Total : 70 points
***
## Code review

During Iteration 2 we encountered a number of small problems in: adding user to the db,adding messages to the users objects, and more ... because we are a team that usually work together, each one helped to each other in this problems.

I want to share with you a serious problem that **arik-le** encountered when working on edit user page , when selecting a club house the users of this clubhouse apear but when selecting again a different club house the old users still apear.
**royok17** checked the problem in the web and found a good solution.
In this [issue](https://github.com/arik-le/A-Home-For-Every-Child/issues/60) you can see the problem and solution shared in public.

Author: arik-le
***
## Testing
``
#### Scenario for testing.
- US5 Administrator will be able to add/remove a club house.
  * create club house in the system.
  * add club house to database.
  * check in database and app that club house is added. 
- US11 parent/teacher will be able to read personal message
  * send message to other user.
  * check in the other user for reciveing that message.
- US14 guide will be able to send personal messages to parents
  * send message to other user.
  * check in the other user for reciveing that message.
  * check in guide outbox for that particular message.

update: 27.5.17 -> all this scenrios are checked an verified.
***
## Retrospective

you can see the end of iteration screen shot [Here](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects#after)

#### planing VS Execution
1. Send and Recive Messages
   our main goal in this iteration was to add the abilty to send private messages between users , and even send general 
   messages to clubhouse's parents or teachers , we accomplished most of our goals , we still have issues with general 
   messages to all users in the clubhouse but we will be done with it soon .

2. User and ClubHouse Management
   another goal was to organize the user and clubhouse management  - to be able to add and edit users and to be able to add and edit clubhouse.
adding both objects is done and working perfectly , edit user which means edit details for user and upload the changes to the Database or the abilty to delete the user from the app and from the DB, same for clubhouse . both options are mostly done - we need only to show the success operation (editing or deleting) on the app (visual).

3. Initial Design

     * User Management - add or edit(change details or delete) - DONE.
     * Clubhouse Management - add or edit(change details or delete) - DONE.
     * Inbox - DONE.
     * Outbox - DONE.
      * Add User - DONE.
      * Edit User - DONE.
      * Edit ClubHouse - DONE.
      * Add ClubHouse - DONE.
      * Main Page  - DONE.

4. Functionality 

     * Send Private Message -DONE.
     * Send General Message -DONE.
     * Show Messages - Inbox/Outbox -DONE.
     * Add User to the system -DONE. 
     * Edit User- DONE. 
     * Add ClubHouse to the system -DONE. 
     * Edit ClubHouse - DONE. 

5. nothing to compare with recent iteration (iteration 1)


#### what was working well
1. accomplish the  functionality of all what we have planned.
2. make A good base for our application that will help next iterations.
3. figure the best practice to work with the DB as early as possible.

#### what we need to improve
1. more testing of out functions and their effacts on the app.
2. improve the app visual apearence and make it more user friendly.

***

### Lecture implementation
we learned several things from the lecture, for example: Lecture 4 - design, we learned to make a format of what we want to acomplish from this app on the visual basic,by this format we worked and made an intial design of the app's major functions and tools. Lecture 5 - planning, we learned to plan our time more effective by sperating major assignments to little ones and because of that we could spread them to all team members , also we scheduled the entire iteration by steps we need to finish in a period of time , becasuse of all of this implementions we achived a lot and finished most of our work for this iteration.


***
## Deployment 

we use firebase , you can see our devolopment at this moment in this [Link](https://bilyisr-242e7.firebaseapp.com/)

 #### For Login to the app use this details:
     
     * Login Name: guest
     * Password: 1

***
## Process, Methods & Tools
we all work on personal computers , using visual studion code to work on the app , our main programming language is JavaScript and we merge the codes with pull and push commands by using the git commands and commit them , we try to commit as much as understandable to other team members for better communicate.

***
## Feedback from client
Hello to our programmers, we saw the prototype that you sended to us and the app look really good. we really appriciate if you could add an image into the general messages section. we think that work in desighn is needed but we like the idea behind the project. we so appriciate your hard work.
Best Riggards A-Home-For-Every-Child in Israel.
- received in 25.5.17
***

## Risks treatment

* Application complex more then we think- deep research in stackoverflow about solutions or ask the academic staff.
* Lack of knowledge of developments software - Lots of reading on internet and talking with Yaacov really improve us and our knowledge with angular2. We become an experts.
* Unsatisfied client - We talked to Nurit every week to be sure he likes the app. Nurit was really impressed and we become really close so we felt open to talk about every needs in the app.
* Going off schedule - the Scrum master- arik organize a Great scheduling , and lots of hours working on app would make us complete the app at the time.


***

## Next [Iter3-Future Y](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter3---Advance-programming-on-users-types) Planning

### In the next iteration we will work on: 

#### User Stories

* US5 Administrator will be able to add/remove a club house.
* US15 guide will be able to send general messages to parents.
* US8 Administrator will be able to delete messages.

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




