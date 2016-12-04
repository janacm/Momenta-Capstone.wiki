##Customer Meeting 15: December 1

**This week's progress**
* Joe  
  * Pushing APK to the play store  
    * This is done through CircleCI  
    * On the automatic build of Production  
  * Does not need keystore anymore  
  * Some bug fixing 
* Landscape bug 
  * Fixed by khalid  
* More testing  
* Documentation 
  * Is there a sample setup documentation on the wiki  
  * How To Develop Guide, listing what technologies is needed and etc. 
* Future Plans 
  * Issues on backlog with Github  
  * Keep Miguel involved  
  * Can do the Heuristic evaluation on UI  
* Miguel Usage 
  * Tracking progress running competition  
  * No bugs, using calendar integration 
  * Investors  
    * See if we can get funding  
    * Getting contributors as an open source 
* Nnamdi  
  * Lots of bug fixing  
  * Gradually open up audience scope by moving to an open-beta

##Customer Meeting 14: November 24

**Topics**
* Status update  
  * New link https://play.google.com/apps/testing/com.momenta_app 
  * Large time logging bug done  
  * Making progress with badges 
  * Decided against continuous deployment  
  * Espresso UI tests  
* To Do  
  * Landscape mode bug  
  * Discuss open-source  
  * Check why interval is not popping up accurately 
    * Confirm on Zenhub  
  * Why are our tests passing, but then features breaking (Google integration) 
    * Try catching exception on execute()  
  * Investigate other ways to upload straight  
  * Create new APK from prod, update version code in build.gradle  
* Demo 
  * Show espresso tests during demo  
  * Show google integrations  
  * Present process, Github etc.  
  * Should have a business meeting 

##Customer Meeting 13: November 10

**Upcoming Tasks**
* Progress bar changes color upon completion 
* New Bug 
  * Crashing intermittently when adding time (only on Miguel's phone though) 
    * Push to play store, and send bug report on crash 
    * Logging huge amounts of time when calendar integration is on  
* Check why interval is not popping up consistently  
  * Might be because of the kind of alarm we're using… 
  * Battery draining consideration  

**Accomplishments**
* Over snoozing 
* Add testing video to presentation 
* Jing recording  
 


##Customer Meeting 13: November 3

**This Past Week**
* Vedha 
  * Dashboard logic  
* Khalid 
  * Dashboard UI 
* Joe 
  * Awards 
  * Working on building from Circle CI straight to play store  
* Janac 
  * Feedback from Tim 
  * Decided on code freeze  
* Nnamdi  
  * Integration with google calendar 
  * Team goals

**Looking Forward**
* Refine dashboard 
* Deploy APK  
* Circle CI to Play store push

Customer Feedback
* Overall productivity should show up first 
* Will come for our demo  
Code freeze end of this week 

##Customer Meeting 12: October 19

* Update 
  * Test cases 
    * Almost done. Problem with mocking firebase, but solved now 
  * Integration 
    * Some progress with understanding API  
  * Dashboard 
    * Needs to be laid out  
  * UI Testing 
    * New android studio allows for recording test 
  * Badges 
    * Lower priority than fixing functionality bugs 
* Push hard during reading week because its going to be way too hectic later 
  * Have you been using the app 
  * Waiting for the dashboard before starting to use it consistently 
    * The reminders are working for him. Not that he's distracted by wastes of time, but too many things to do. Helps focusing on one task a time. 
      * Was annoying at the beginning but less annoying over time 
      * What would make it less annoying? 
        * If we could configure alerts. Something less invasive. But for now focus on the functionality.  
* Setup play store by EOD  
* Code freeze after  
  * Dashboard 
    * Khalid and Vedha 
  * Integration 
    * Nnamdi and Janac 
  * Builds and Tests pass  
    * Joe (and everyone)  
  * Stable version  
  * Simple badges 

##Customer Meeting 11: October 6

**Our Update** 
* Nnamdi - Completed some unit tests around FireBase 
* Vedha - Dashboard work done, completed for next week 
* Janac - Worked on integration, will get more details. Also looked into the Play Store accounts 
* Joe - Worked on visual tweaks for the log, awards 
* Ali - Finishing Wiki
 
**To-Do**
* We need to look into code freeze date, discuss with Janac 
* Complete tests - Unit, UI 
* Establish tasks for remaining time left before end of semester 
* Finalize QA strategy for presentation 
* Dashboard screen work needs to be done, Awards as well 
* Adding all documentation onto GitHub - continue doing it 


##Customer Meeting 10: September 29

**Our update** 
* Gave him updated APK 
  * Fixed overflowing titles  
  * Fixed sign out crash  
* Has he used it? 
  * No because his phone was broken, but will use it next week 
 
**To do**
  * Espresso Tests 
    * Should be done 
  * Dashboard 
    * Have a logo 
    * Summary of goals  
    * Sum of deadlines - activity  
  * Integration 
    * Reverse calendar 
      * Lets people see how busy he is  
  * Working awards 
  * 1 week sprints starting from the day we give Miguel APK 
  * Make a website 
    * Low priority 
  * **Publish it privately on play store**
  
##Customer Meeting 9: September 13

* Should we keep dashboard? 
  * Keep it for now 
  * General overview of what more you need to do to complete the tasks 
    * Overall completion of all goals 
      * Sum of all deadlines - sum of all time towards goals 
    * Motivational screen, "your close to the to the target!"  
  * Janac: Have an option for changing the interval time from the popup screen 
  * If we archive tasks, then I want an ability to see  
  * JSON Export 
    * Don’t need for now  
  * Show goals in your Google calendar  
  * Investigate  
    * Ability to integrate with other apps 
    * IFTTT (If This Than That) 
  * Disable broken screens   
* What do you need to start using the app?
* Feedback  
  * Awards screen is good 
  * Bar instead of a circle bar graph would be  
* Bug  (these have been added to zenhub) 
  * Text overflow on add time screen (the title of the goal)  
  * The label on the top of the select screen task has overflow 
  * Fix layout of add new  
  * Glitchy sign out   
* Ideas 
  * Level system  
 
* **TO DO:** 
  * Fix minor bugs 
  * Investigate integration 



##Customer Meeting 8: April 6

**Customer evaluation**
* Hand in anytime between today and end of semester 
 
To do
* Missing the arrow to get the descending 
* Keep it next to the sort icon (not in the popup)
* Helps with layering the screen 

**Scrum**
* Nnamdi
  * Last Week
    * UI integration tests
    * Delete button
    * Removed fragment labels
    * Removed default activities
  * This Week
* Joe
  * Last Week
    * Unit Testing
    * Espresso Testing 
  * This Week
    * Complete Test cases
* Ali
  * Last Week
    * Finished status report
    * Populating stats fragment with graphs
      * Graph View, NP Android chart
      * Not many cases that deal with populating graphs within fragment
  * This Week
      * Getting graph onto fragment
* Vedha
  * Last Week
    * Backend Tests 
    * Getting the POST to work 
  * This Week
    * Auto-complete for entering activities 
    * Login and OAuth2 
* Khalid
  * Last Week
    * Testing edge cases
    * Tests for different activities 
    * Fixing merges
    * Working on the add time slider
* Janac
  * Last Week
    * Implementing Zenhub

**Notes**
* Input time 
  * Calculator style input
  * Keyboard input
  * What should be the max time of hours 
  * Should we have another 
* Features
  * Should think about repeating events 
* QA 
  * Unit testing 
  * Espresso UI 
  * Pretty much everything is tested 
  * Stress testing
* Code reviews 
  * Tools to use beside Garett
* Usability testing 
  * Nielsen 
* Add 400, 401 failure test cases for backend tests 
* Customer creates several bugs that we fix every 
  * Very involved in the process  
* Change Miguel's UI class to SEG3125
* Explain that mocks will be more useful later once we have more data 

Miguel 
* Weekly 
* Day
  * Per day is higher priority 
* **Both day and weekly should be available**
  * Think about someone who makes a list of task for the week on Sunday night for example. 
* Team goals
  * We create a goal for the team 
* Milestones 
  * Should we convert those to sprints
* Make a plan for the summer 
* May 16th or later for giving the APK for UI course (2nd assignment video tape eval) 
  * Miguel is not teaching the course, Fadi Malek/Al Osman
* Zenhub
  * Can we add the other pipelines to the burndown 
* Top priority feature  
  * Login 
    * How to handle offline login
  * Visualization ,
    * Fake data 
    * Show what the functionalities you would offer at the end 

**Samira - Add a timeline with the events that are to be completed over the summer. High level design, as to "have this done by october/november" so we can show it to the customer. Semester two we will focus on…"blah blah". Maybe add deadlines.**


##Customer Meeting 7: March 30

Feedback from APK
* There is a bug when you enter an interval that doesn't have an hour
  * If he doesn't put any hour value, just default to zero 
* When you start the application, there are a bunch of pre-loaded tasks 
  * Just destroy them 
* The word fragment won't be there 
* Visualization of activities, graphs charts next iteration 
* Top priority
  * Keep going on the testing, QA 

**Scrum**
* Vedha
  * Last Week
    * Added backend tests for server 
  * Next Week
    * Will push to git
    * Will add Mock db so online/offline testing 
  * Question
    * Is it important to test if the server is down? No doesn't make sense 
* Khalid
  * Last Week
    * Setting up QA presentation 
    * Pushed some code for adding time to task
    * Working on tests for that 
    * Created framework for slider, but it is not linked yet 
      * Miguel definately likes the slider for the time 
  * Next Week
    * Link the slider for the task
    * And the UI/unit tests 
* Nnamdi
  * Last Week
    * Adding test cases for view activities 
    * We added unit test cases for the actually model 
    * UI test
    * Sorting by name, date created and last modified
  * Next Week
    * If we have two screens communicating, have a test that tests that link 
    * Add an ascending/descending arrow should up after you filter 
* Joe
  * Last Week
    * Working on testing add activity on the UI side
    * Used Espresso for testing in the input 
    * Tests are part of the build
  * Next Week
    * We should look into caching 
    * Miguel
      * We could have different targets, one for dev that doesn't have all the tests
  * Next Week
    * Finish up test cases for that activity 
    * We should look into POSTing to the db 
* Janac
  * Last Week
    * POST request, view activity, QA presentation 
  * Next Week
    * Working on QA presentation with Khalid

QA presentation
* Decide who is presenting
* Be sure to mention CI, mention the number of test cases we have now and how many we will have at the end 
* Show the gradle CAT during the presentation and show the test results html 
* Send presentation to miguel before april 7 

**Note: I forgot to mention yesterday that I would like to have the ability to delete an existing activity.**
**Also, don't forget to remove the list pre-defined activities (the ones coming with a fresh installation).**


##Customer Meeting 6: March 23

* Expecting 
  * Clarified how to access APKs on circle CI
  * Every Tuesday Miguel with load the APK
* Tools
  * Integrating with other APIs
    * Google Docs and other APIs 
  * Exporting features 
    * Export as a iCal file 
    * The user selects what the users want to export, most importantly the upcoming activities 
 
**Scrum meeting**
* Joe 
  * Last Week
    * Worked with Ali to get the hello world ping done 
    * Displayed this in the app 
  * Next Week  
    * Not sure what to do next
* Khalid
  * Last Week
    * Working on adding time for specific tasks 
    * Thursday and Friday, extracts all the current tasks on 
  * Next Week
    * Working on slider during the coding session 
* Nnamdi
  * Last Week
    * One bug got closed by inability to reproduce
    * Added the 5 priorities levels 
    * Offline DB (sql-lite) conversion to json 
    * Max length of activity: 64 chars
  * Next Week
    * Add a description field 
    * Started looking at sorting/filter by priority, time 
    * Try moving data from local to persisitent
* Ali
  * Last Week
    * Hello world ping with Joe
    * Found a few things to try to POST data 
    * Started status report 
  * Next Week
    * Continue on unfinished work
* Vedha 
  * Last Week
    * Worked on Oauth
    * There is a bug that needs to be fix
  * Next Week
    * Needs clarification 
* Janac 
  * Last Week
    * Oauth, deciding technologies 
  * Next Week
    * Start implementing the new technologies
    * QA presentation
      * Show multi-layer testing (ui, business layer, data access (tests the DB connection)) 
        * Load testing, system performance testing  
        * Need to start testing for real 
      * Liam will want to see how many tests are passing/failing, number of tests per component
      * Data access layer level tests, can use unit tests here as well 
      * Mock layers 

To do, in order of priority 
  * Focus for this week is testing 
  * Sorting/filtering 
  * Figure out persistency 
  * Graphs, analysis trends 

Other notes 
  * Status report
    * We gave Miguel a release 
  * Check out other notes 
    * https://github.com/swagger-api/swagger-ui


##Customer Meeting 5: March 16

**Scrum meeting **
* Joe 
  * Last week 
    * Worked on settings to set interval time 
    * Now setting the time actually works 
    * APK: Make sure Miguel can access the builds
  * Next week
    * Hello world ping: will help on Android end 
    * Blocked
* Nnamdi
  * Last Week
    * Created the log screen with two lines of input 
    * Added feedback for adding a task 
  * Next Week
    * One bug: When you're adding a date, it resets to zero or something
    * Visualization of the tasks you have completed, histograms, graphs
    * Find something that works well with mongodb 
* Khalid 
  * Last Week
    * Worked on initial setup of the dashboard screen 
    * Created a few mockups earlier in the 
    * Slideshow by Miguel 
  * Next Week
    * Working with Nnamdi logging time screen 
* Ali
  * Last Week
    * Backend, implemented and communicating with the server
    * Looking into how we can use from Android 
  * Next Week
    * To start coding the implementation for access DB from Android 
* Vedha
  * LW 
    * Handling the http requests 
    * Organize the database schema 
    * Hard coded basic authorization working 
  * Next Week
    * Finalize database schema 
* Janac 
  * Last Week 
    * Getting the MongoDB actually working
  * Next Week
    * OAuth 
    * How to push the local db to the MongoDB
    * Finalize schema, gamification 

* Next steps
  * Logging the time first
  * Sorting the list, filtering the list
  * Priority 
    * Very High, High, medium, low, very low

* Miguel questions
  * Look into UI level form validation 
  * Not being able to enter invalid inputs
  * By the next meeting have
    * Authentication via OAuth 


##Customer Meeting 4: March 9

* Class diagram
  * Try to make something small at least
* Database schema
  * Need to finalize this
* Prototype update
  * Able to add tasks
  * How do you like being able to add the time this way
* What would be nice is
  * To have a continuous integration, and deploying the apk
  * Every time we meet
    * In the release folder put APKs there
    * Start doing this immediately
    * This will help us with tracking, add a README file listing the changes
  * Google app store ID
    * Check if there's a way to hide it from the public
* Settings
  * You set your work day
  * You set your interval
  * Ringtone
* Google event notifications
  * Email,
* Suggestions:
  * Log screen
    * Have input fields for the task title
      * Goal time
      * Pressing enter goes down to the next field, and pressing enter again adds the task
    * Pressing the plus button causes the
      * Modal window to pop up, if we want to add more info such as priority
  * Sort activities, for example less time to more time
  * Top Priority for front end is to have it so that touching the activity is
* Import or export activities

* **Scrum Notes**
  * Joe
    * Last week: not much
    * Next: settings, log activity, set up the APK
  * Vedha
    * Next week: Figure out how to organize the database structure
    * Miguel: Document the structure
  * Khalid
    * Next week: Working with Nnamdi and Ali, and investigating bugs
  * Ali
    * Last week: Focused on the deliverable
    * Next week: Class diagram, screen flow, UI and core functionality
  * Nnamdi
    * Last week: Workign with Ali and Khalid
    * Next week: Adding detail for specific activities

**Decide on management tool by the end of this week**

##Customer Meeting 3: February 24

**What has been done since the last meeting?**
  * Vedha
    * Worked on heroku
    * We have mongodb setup
    * We just need to integrate the front end
  * Nnamdi
    * Working on android app
    * Brought the notification feature to the app
    * Has a prototype built
    * It is a broadcast service
    * Q: Memory usage
      * You set the alarm, and android takes care of it
  * Khalid
    * Finishing up mock ups
    * Testing out different tools (photoshop) for storyboarding, wireframing
    * M: Don't spend too much time on prototyping
      * Focus more on development, especially for the sake of the analysis report
    * Analysis report
    * High level architecture and db schemas**
    * Use cases are pretty clear
    * Deployment diagram to show all the components of the system, showing all the interfaces
    * Use good tool for UML diagram: draw.io
  * Joe
    * Setting up the Circle-CI
      * Now all the framework is there, we can add a test case
      * Can have emulator for UI testing and also unit testing
    * Started looking through settings screen
    * Created instructions on how to create test cases
  * Ali
    * Started implementing various activities
    * Starting the project status report
    * Wants to discuss more UI questions
  * Janac
    * Issue with firewall
      * Eduroam is very restrictive
      * No workaround for this at the moment

* TO-DO
  * Pick a time to meet work on Analysis report
  * Send to Miguel by Monday
  * Meet on Wednesday

##Customer Meeting 2: February 10

**Feedback From Miguel:**
* Requirements are Good
  * Make sure not mix up the deliverables with customer reqs
  * Device support
  * Android Version Support
    * Can implement
    * Should be able to support 70% (NF Requirment)
  * Have a wiki for how to add a method + test + selendroid
    * Dev has to be clear for the team
    * Develop from start to finish together
  * The hello world for customer
    * Good clean architecture
    * Better to have one screen done full stack
  * Check for QA report from circle ci

##Customer Meeting 1: January 27

_**What would make Momenta Successful?**_

Momenta is a successful productivity app if it helps the user spend their time more productively

**To-do and Things to think about**

* Create a list of use cases
  * Link the use cases with the mockup diagrams
  * Have two columns, pre-conditions, post-conditions, user stories
  * Text format
* Legal
  * Videotaped evaluation requires waiver signing
  * Even with surveying
* UI Prototype
  * Maximum deadline 20 days after course starts in May
* Persistency is needed in MVP
* DB choice is personal requirement
* Have some research for what version you want to use and why
  * Hybrid vs native
  * Recent android vs old
* Research potential market
  * Pomodoro pages , feasibility market study
* Security
  * Someone can steal my information and knows what I do when I do
  * Not android screen takeover
  * Sharing/selling the data?
    * Privacy concerns
* Divide tasks by use cases instead of architecture
  * Mention that we have a figurehead for each
  * There are difficulties with this, in terms of merging, committing code etc
  * Better to make this decision early
* Be very picky about design report
  * Various diagrams should be very good
* Draft
  * Iteration 1: user story doc instead of design report
  * Iteration 2: design report
* Non-Functional customer requirements are:
  * Multilevel testing
    * UI layer
    * Service layer
    * MVC
      * Test each layer
      * QA code coverage
        * This is for us
* User stories
  * Combine agile cards with
  * Use case diagram, textual use case, related mockups label figures
    * SRS doesn't have to be too formal, just group by categories
    * Try to have this by next meeting with miguel
* Questions for Miguel @ next Meeting
  * SRS vs Use case diagram
  * See if we missed use cases
  * See if we missed use cases
  * Do you want your own document?
  * Do we need contract descriptions
  * Note: I should compare against our mandatory deliverable


