
## 2024-10-13
* Abde - Small team meeting, CRC Cards and problem description were discussed. Figma training all around

* Abhro - Worked with group to complete CRC cards

* An - Discussed problem description, create and review CRC cards

* Pranav- Helped create CRC cards

## 2024-10-14
* An - User Stories discussion, created UI models for different users

* Abhro - User Stories discussion, created different UI models for storyboarding

* Abde - Worked with the team to figure out a proper UI, and discussed user stories

* Chathila - Worked with the team classify risk level for each story and setting goals for halfway checkpoint

* Chathila - Worked on the mock up screens for user login, creation and profile viewing/editing

* Kempes - Worked with team to create rough sketch of admin, entrant, and organizer views

* Pranav Penmetsa- Highlighted User Stories for halfway checkpoint and Working on designing mock ups for the UI

## 2024-10-20
* An Huynh- Initialized peoject code, discussed database design and created some UI for few pages

## 2024-10-29 - Finishing UI mock ups based on project part 2 feedback
* Chathila - Aided and finished the UI mockups for the Entrants

* Chathila - Noted all the user stories and converted them to issues and initialized a kanban board for tracking

* Abde - Finshed all the UI mockups for the entrant 

* Kempes - Aided with finishing the UI mockups for Entrant

* Pranav - Aided in making the Admin and the organizer mockups

* An - Aided in making some mockups

* An - Identified a user via the device id

## 2024-10-30 - Check in with Carlin at the lab and further planning 

* Abhro and Chathila - Identifying tasks to be done before feature integration and some DB planning

* An, Abde and Pranav - Finished up the UI mockups for all 3 roles

## 2024-10-31 - Group allignment and Team work session

1. We agreed to have Abde, Abhro and Kempes to work on the Organizer side of things.
1. An and Pranav will work work on the Entrant side of the app.
1. Chathila will work on all of the Admin features.
1. Refined our idea of storing the data on each collection - but we still have think of a way to manage notifications.
1. We decided to use DTO's and a db helper class to centralize backend operations, and ensure that we interact with Firestore in a unified way.

* Chathila - The Topbar and the Navigation tabs are implemented in main activity. The initial Admin fragment is setup along with the structural fragments that would come next
* An and Pranav - Finished the Entrants dashboard and View and Edit user and facility profiles screen\
* Abde - Finished basic layouts for organizer view fragments

## 2024-11-01 - Separate group work sessions

* Abde - Working on the organizer fragment implementations for buttons and listviews etc.

* Abhro - Started working on organizer dashboard. Also created events DTO, and DB helper methods for organizer backend operations (fetching an organizer's events etc.)

## 2024-11-02 - Separate group work sessions

* Abhro - Implemented way to track Device ID, and handle user profile based on this (create new profile if there wasn't one etc). Fully finished organizer dashboard, also completed create/edit/delete events functionality.

* Chathila - Initialized the Admin menu options with user profile retrieval from firebase

* An - Implement feature to track user based on device ID and using it as identification method in database

## 2024-11-03 - Separate group work sessions + SCRUM meeting

1. We discussed the current state of the project. The majority of the organizer work has been completed, as well as the majority of the admin work. We will now commence smaller stories that integrate into these two parts, as well as start building out the entrants side of things.
2. We delegated out responsibilities and "deliverable owners". Abhro is overseeing everything organizer related, Chathila is overseeing everything Admin related, An is overseeing everything Entrants related, Kempes/Pranav are overseeing the UML creation, and Abde/Pranav are overseeing everything related to testing. Note that this does not mean we are solely working on these parts only, rather that the corresponding people are "in charge" of driving that deliverable through.

* Abhro - Implemented events detail page for the Organizer. Let's organizer view which entrants are waitlisted, invited, etc, as well as all other event details. 

* Chathila - Implemented Admin functionality to retrieved all uses and removing a user from DB

* An - Bringing up features allowing users to sign up for entrants profile

## 2024-11-04 - Separate work sessions

* Abde started on the javaDocs and the jUnit testing for all files.

## 2024-11-05 - Group Work Session + Team Alignment Meeting

* Chathila - Updated the team on the progress on the Admin side of the issues for half way check point. By EOD I was able to Finish Event retrieval and Event deletion by and Admin. Also added a procedure to authenticate a user as an Admin
* Abde - Continued working javaDocs and action testing, added button to temporarily join an event without using QRCode.
*An - Started working on event details screen for users

## 2024-11-06 - Major group meeting + Continued work on individual assignments
1. Touched base one last time base before the project half-way point deadline. Connected with Carlin about what he's expecting in terms of requirements and what's wanted from us by Friday 4:00 pm. 

* Abde - Completed a majority of the action tests.
* Abhro - Completed functionality to incorporate posters into the organizer side. Organizers can upload posters, edit posters, and view them as well in event details. Also built out full lottery functionality to pick users from waitlisted, and invite them (notification not done as this was not part of the halfway reqs). 
*An - Finished implementing features allowing users to leave waiting list and accept/decline invitation.

## 2024-11-07 - Continued individual work

* Abde - Completed javaDocs, helped review UML diagram
* Kempes and Pranav - worked collaboratively on completing and refining the UML diagrams, ensuring clarity and accuracy for all components of the 
  system.
* Abhro - completed functionality for allowing organizers to clear entrants from waiting list, invited list, and declined list, as well as UI improvements. Oversaw and ensured organizer portion of app meets specifications.

## 2024-11-08 - Project Part 3 touch ups

* Chathila - Fixed some logicals issues when joining events and did some bug fixes

## 2024-11-18 - Task distribution and Planning for Project Part 4

* We distributed the remainder of the user stories complete and assigned it to members

## 2024-11-23 - Notification Modelling and Dispatch Plan

* We focused on creating a robust plan for handling the notifications that is to be dispatched by the Admin and the Organizer. We agreed to use a DTO for notifications like we already do with users and events. We also agreed to have a notifications fragment that could be accessed at the Topbar of our application

## 2024-12-01 - Application test run / Merging final features

* Focused on doing a prototype run of the application. to ensure that we comply with all the mentioned user stories for this application.
* Addressed bugs as we found them
* Completed all the notification dispatch logic from the organizer and the Admin



