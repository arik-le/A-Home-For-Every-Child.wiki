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
* [Client Feedback](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#feedback-from-client)
* [Deployment](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#deployment)
* [Lecture Implemention](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#lecture-implementation)
* [Process&Methods](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#process-methods--tools)
* [Risk Treatment](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#risk-treatment)
* [Next Iteration](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter1---Basic-Design-&-DB-Connection#next-iter2-future-x-planning)
***
## Iteration Goals 
In this iteration we will focus on bulding a template design of the app, also we will work on the login page and build initial Database system.

we will put relevent to this user stories:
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
2 weeks.
Until 14.5.17
***
## Screen shots

#### before:
![Iter1](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/%D7%9C%D7%9B%D7%99%D7%93%D7%942.PNG)
#### after:
![Iter1](https://github.com/arik-le/A-Home-For-Every-Child/blob/master/uploaded%20files/iter1%20-%20after%20SS.jpg)
***
## Documentation

* [ZFR](https://github.com/arik-le/A-Home-For-Every-Child/wiki/iter0-zfr)
* [Prototype](https://github.com/arik-le/A-Home-For-Every-Child/tree/master/prototype)
* [SDS](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds)
***
## CRC Cards 

in this iteration we will focus on User and Admin CRC Cards.
you can see the cards in this [Link](https://github.com/arik-le/A-Home-For-Every-Child/wiki/sds#crc-cards--class-diagrams).
***
## Points Summary

* Add an login page - 10 points
* Deploy initial admin's setting page with basic working functionalities - 20 points
* Creating basic database tree - 20 points
* Save manually users on database - 10 points
* Setting up the development environment - 10 points

Total : 70 points
***
## Code review

During Iteration 1 we encountered a number of small problems such as: designing the login page, building the navbar, building the categories for each function in the system, and more ... because we are a team that usually work together, each one helped to each other in this problems.

I want to share with you a serious problem that i had at the beginning of development and this inability to synchronize our system with the firebase databse. after hours of sitting on the code I tried even use the site stackoverflow and finally, **arik-le** found a good solution to the problem.
In this [issue](https://github.com/arik-le/A-Home-For-Every-Child/issues/50) you can see the problem sharing and the solution to it.

Author by: royok17
***
## Testing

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

## Deployment
you can see our devolopment at this moment in this [Link](https://bilyisr-242e7.firebaseapp.com/)
***
## Retrospective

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
## Lecture implementation
In this iteration we worked a lot on imagine how the database will be , we implemented a trees to check how the DB works at firebase, and checks how to extract or insert data to that DB , after a lot of reading we add a success on storing users in the DB for our login method , what we implemented from the Lecture was team work and deep research on what we need, we were very glad with this results and we agreed to continue with this path.
***
## Feedback from client
Hello to our programmers, we are very pleased to hear that you are continuing to develop the application and we greatly appreciate your investment in this project. We have seen your prototype and future planning and we think that we are in the same Thoughts and that you really succeed to see what we're looking for.We look forward to hear about further  advancements.
Best Riggards A-Home-For-Every-Child in Israel.
- received in 10.5.17
***
## Process, Methods & Tools
we all work on personal computers , using visual studion code to work on the app , our main programming language is JavaScript and we merge the codes with pull and push commands by using the git commands and commit them , we try to commit as much as understandable to other team members for better communicate.
***

## Risk Treatment
* Requirements changes by the client - We had some meetings. Nurit asked for some changes, we told him which are be available and which are not, so we asked him to be specific in the most important changes he need. We summarize all the changes and really did the most relevant one in the short time we had.
* Application load - Great work with good algorithms made us achieve a great preforms.
* Lack of knowledge of developments software - Lots of reading on internet really improve us and our knowledge with JavaScript tools on DB and Built Methods. 
* Unfamiliarity with the development environment - Pretty the same as above.
* Unsatisfied client - We talked to Nurit every week to be sure he likes the app. Nurit was really impressed and we become really close so we felt open to talk about every needs in the app.
* Going off schedule - Great scheduling and lots of hours working on app would make us complete the app at the time.
* Lower app performance as a result of operation updates - We still waiting to finish the app to see how we can deal with it, and if we need.
***
## Next [Iter2-Future X](https://github.com/arik-le/A-Home-For-Every-Child/wiki/Iter2--Messages-Sections-and-DB-Objects) Planning

### In the next iteration we will work on: 
#### User Stories

* US5 Administrator will be able to add/remove a club house.
* US6 Administrator will be able to edit user/club house.
* US7 Administrator will be able to change user permissions.
* US11 parent/teacher will be able to read personal messages.
* US14 guide will be able to send personal messages to parents.

#### Design

* Guide/Social-Worker Home page
* Guide/Social-Worker Massages Section.
* Pesonal Massages box.
* General Massages box.

#### Functionalty

* Send Massage to User
* Recive Massage from User
* Show all Massages per User

