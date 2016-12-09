##Meeting 21: November 28

**What was done last week**

* Play store description update https://play.google.com/store/apps/details?id=com.momenta_app
* Unit tests by Nnamdi
* Uncommitted fixes from Khalid
* Badges by Joe

**What needs to be done before final demo?**

* Remaining bugs
* Need to commit the fix for the dashboard rotation issue
* Review Zenhub
* Vedha will post Badges 
* UI Clean up by Khalid
* When to have post-demo meeting?


##Meeting 20: November 21

**To-Do List**
* Fix play store description
* Need to fix bug when rotating screen and swiping
  * Nnamdi & Khalid may know why this is happening
* Send Vedha APK
* Icons, Badges
  * Khalid, Joe & Vedha
* Leftover features
  * Autocomplete
    * Janac
  * Inspirational Quotes
  * Onboarding
    * Vedha

##Meeting 19: November 7

**Looking Ahead**

Sprint 1: November 7 - November 14
* Review Zenhub
* Auto-Complete feature
* Archive
* Over Snoozing
* UI Tests
  * Dashboard
  * Awards
* Unit Tests

Sprint 2: November 14 - December 5
* Code Cleanup: Remove Unused Libraries
* Upgrade to William chart
* Award Badges
* 'Seek Bar' alignment
* Onboarding

**Beyond Capstone**
* Public Release
* Design a website
* Post capstone meetings

##Meeting 18: October 17

* Agenda:
  * Developer account
    * We need to create a developer account so that we can login and see how new features look and function
  * Create a mock DataBase
    * This is mainly for testing, we have to see how the DB is updating and ensure proper functionality
    * We also have to create test cases to make sure data is being stored properly
* To be Discussed:
  * Screen Takeover issue
    * If the user does not respond to the screen takeover, it continues to use the user's battery
    * Potentially have a timeout feature that closes the screen takeover if a user has not responded in a certain amount of time
  * UI improvements
    * Continuously check how the UI can be improved
  * Non-goal tracking
  * What happens to a goal that has been completed or the deadline has expired?
    * The goals should be archived and the user be able to see these goals in order to track progress and review what they have accomplished

##Meeting 17: October 3

What is everyone working on?
* Janac 
  * Integrations
* Vedha 
  * Making progress on dashboard hope to be done by end of week
* Jonathan 
  * Did progress bar for activities...gonna test progress bar and debug
* Khalid
  * Working on the badges 
* Nnamdi
  * Testing new features
* Ali
  * Badges approved, keep making more
  * Keep updating Wiki

Outside of development:
* Look into publishing on Google play store
* Seek feedback from Miguel
* Start looking into Presentation next month
* Try testing the application with potential users
  * More Heuristic Evaluations 


##Meeting 16: September 26

* How far along are we?
  * Group Consensus is the application is approximately 75% done
* What still needs to be finished before the project is complete?
  * Onboarding should be the next step.
  * Testing needs to be done on new features
    * Testing should also be done along the way while developing new features
  * We must also complete MVP features before publishing app
  * Complete Dashboard
  * Finish awards
* Next Steps
  * Integrations
  * Google Calendar
    * Auto Scheduling (Google API)
    * Reverse Calendar
  * UI Implementations
    * Badges
    * "Done" button
  * Sign-in feedback
  * User information display
* Features customer needs completed:
  * Dashboard
  * User encouragement
  * Archive view
  * Algorithm for overview of user progress


##Meeting 15: September 13

**Primary Goal: Get miguel to use the app**


**Todo:**
  * Provide the latest APK  (1)
  * Requirement Gathering (Iteratively) (2)
    * We haven’t been continuously gathering requirements from miguel
    * We should all start using the app and find out what can be added/fixed
    * UI evaluation with potential users (friends & family)
    * Timesheets
  * Activity based awards (3)
  * Momenta account on gmail (1)
  * Decide what we want to do with the dashboard (1)
  * Onboarding (2)
  * Finalizing the award section (1)
  * Inspirational quotes for full screen takeover (3)
  * Do research to implement long press button (2)
  * Fix Award Screen (1)

**Numbers beside task represent priority (1 highest, 3 Lowest)**

**Create Sprint Dates:**
* Sprint 1: Sept. 13 - Sept 20
* Sprint 2: sept 20 - 27
* Sprint 3: Sept 27 - October 4

##Meeting 14: August 17
**What was accomplished during the last sprint?**

* Joe
  * Work done
    * l10n
    * Did pull request
  * Next step
    * Coordinate with vedha for awards
* Nnamdi
  * Work done
    * Trends
  * Next step
    * Experiment with Dashboard 
* Khalid
  * Work Done
    * Polished up the Add new task by finishing the fab work and overall made the activity look better. 
    * Havent been able to push my commits cause of some circle ci issues so im gonna hold off on that and work with nnamdi to get things sorted.
  * Next Step
    * Fix a couple of bugs from the issues relating to my work and other tasks if possible. 
    * Work on trends with Nnamdi
* Vedha
  * Created another variation for the gamifications that I have tried to incorporate. 
* Janac
  * Next step 
    * Inspirational quotes, Publishing to app store 
    * Devops, continous deployment
    * Create a momenta gmail account 
    * Will be picking up more work next semester
* Ali
  * Work done
     * Solved DB issues
  * Next steps
    * Migrating documentation to github wiki 
    * Will be picking up more work next semester


##Meeting 13: August 3
**What was accomplished during the last sprint?**

* Joe
  * Work done
    * User session (only show the current user's info), related to updated DB 
  * Next step
    * l10n, will do pull request soon
* Nnamdi
  * Work done
    * add to autocomplete
    * Do not disturb
    * Required a lot of logic to become functional
    * Visualizations for progress bar (circle)
  * Next step:
    * View and Edit activityKhalid
* Khalid
  * Work Done
    * Alternative for add activity screen 
  * Next step: 
    * Finishing up stuff
    * Working with Nnamdi 
* Vedha
  * Work done
    * Researching alternatives for wave progress bar
  * Next step
    * Pull data and represent data in that form 
* Janac
  * Work done
    * https://play.google.com/store/apps/details?id=com.xxmassdeveloper.mpchartexample
    * Zenhub, Collecting Capstone Info
  * Next steps
    * Inspirational quotes, Publishing to app store 
    * Devops, continous deployment
    * Create a momenta gmail account 


##Meeting 12: July 20
**What was accomplished during the last sprint?**

* Joe
  * Work on Login
  * Next step: Set up user session, update database for gamification, l10n 
* Nnamdi 
  * Progress bar
  * Next step: add to autocomplete
* Vedha
  * Gamification award screens 
  * Next step: Pull data and represent data in that form 
* Khalid
  * Alternative for add activity screen 
  * Following pattern from Todoist
  * Next step: Polish up code for that screen, FAB stuff, glitches. 
* Janac
  * Zenhub, Collecting Capstone Info
  * Next steps: Inspirational quotes, Publishing to app store, work with gamification, graphing, and visualization 

* Notes
  * Dashboard
  * Profile page, which has login, signout, picture etc. 
  * Dashboard isn't necessary at this point 



##Meeting 11: July 6
**What was accomplished during the last sprint?**

* Joe
  * Coordinate with Janac about login stuff
* Nnamdi & Khalid
  * Gonna meet up with Khalid and do UI/UX
* Vedha 
  * Needs to push to Autocomplete to master
  * Add to wiki 
  * If tests fail we'll all troubleshoot
  * Full-stack ping 
* Janac
  * Full-stack ping 
  * Use Jcoll's networking doc 
  * Finish login 
* Ali
  * Will be handling wiki and documents 



##Meeting 10: June 22
**What was accomplished during the last sprint?**

* Joe
  * Network API class
  * Able to detect connection
  * Can use this to figure out what to do when phone goes offline 
  * Client side
  * Connection management, need to test pinging through full stack
* Nnamdi 
  * Progress circle for activities, 
  * Improved idea for showing goal progress 
* Vedha
  * "Autocomplete is finished, but its buggy so I'll perfect it by the end of this week"
  * Are you using recommendation API or just history 
* Janac
  * Oauth2
  * Will send tutorials/resources to Nnamdi/joe


##Meeting 9: June 8

**What was accomplished during the last sprint?**

* Janac
  * Got basic auth working on Eve
  * Need to bring into android 
  * https://github.com/nicolaiarocci/eve/tree/develop/examples
  * http://python-eve.org/authentication.html
  * Contacted Miguel, Liam, Ali, Vedha
  * Fixing Android studio and Git issues
* Joe
  * Helper class for wifi data connection
  * Post request which pushes the whole android db to mongodb
* Nnamdi & Khalid
  * We can now add time from the screen popup
  * Slider has been integrated 
* Vedha
  * Spent time on figuring out Login
  * Not a layout issues, manifest issue

* Code review using Github; Make a pull request, and then DO NOT merge. Just close the page. 


##Meeting 8: May 25

**What was accomplished during the last sprint?**

* Joe
  * Fixed the CI build
  * Update to android studio caused gradle changes 
  * Looking into faster build times
* Nnamdi & Khalid
  * Revamped UI
  * Added text-resizing framework
  * http://www.materialup.com/posts/team-management-concept

##Meeting 7: March 17

* **Objectives for today:**
  * Hello world ping through whole stack
    * Ali, Joe
    * Can send HTTP request from android 
  * Authentication on OAuth 
    * Janac, Nnamdi
    * Google Sign-in vs OAuth
    * RESTapi option
  * Sorting list
    * Where to put the UI elements
  * Finalize db schema
    * Janac, Nnamdi
    * User, email, names, etc. 
    * Send local DB as JSON to MongoDB 
    * Synchronization 
      * Needs to update all clients on any change
      * And on change of the db, all clients get updated
        * How to do this? Have a listener for the db changes?
      * Battery drain? 
    * LocalDB requesting to the mongodb 
      * Same structure
      * Janac, Nnamdi
    * Khalid
      * Logging time for specific activity
      * Started on selecting the tasks for each activity, setting up onclick
      * Will be working on individual tasks 
  * Stuff accomplished during this meetup
    * Nnamdi
      * Fixed the null pause bug 
    * Khalid
      * Fixing up git issues
      * Solved, learned to use git bash
    * Joe & Ali
      * The get request works. We fetched some data from the people collection and displayed it in a toast
    * Vedha
      * OAuth Research


##Meeting 6: March 12

* **Objectives for today:**
  * Get everyone set up on backend environment, python, eve etc. 
    * http://code.tutsplus.com/tutorials/building-rest-apis-using-eve--cms-22961
  * Decide bug tracking 
  * Log screen 
  * Task detail screen
  * Add Miguel to the github repo so he can pick up apks from circle ci 
  * Full stack ping 
  * Adding tests 
  * Make sure everyone has a task to work on
    * Joe
      * Interval notification
      * Full stack hello world ping 
    * Khalid
      * Dashboard screen 
    * Nnamdi
      * Task detail screen
    * Vedha
      * Oauth
    * Janac
      * Oauth 
    * Ali
      * Python eve server - done
      * GET/POST for Android studio

* Attendance 
  * Joe, Nnamdi, Janac, Ali 
  * Vedha, Khalid working remotely


##**Meeting 5: March 3**

* Highest priority tasks
  * Analysis + status report
  * Use case: Add task 
  * Questions
    * Local DB
    * MongoDB 
* Who’s working on what right now
  * Joe: Version control, looking into testing  
  * Nnamdi: Version control issues 
  * Khalid: Start working on layout for main activity 
  * Ali: Local DB 
  * Janac: Android contacting DB  
* Decisions made
  * Should the user be required enter a time-goal along with each activity?
    * Yes, If no time is given by the user, a default time shall be assigned to the activity



##**Meeting 4: February 18**
**All-day coding session**

* Backend
  * Got Python server working, locally and on heroku
  * Server can talk to MongoDB
  * Realized there is issue with school firewall and MongoDB
  * To do
    * Use HTTP URL connection to send requests to server
    * Setup REST API on server

* Devops
  * See testing channel on slack
  * Heroku will deploy dev branch on every commit

* Workflow
  * Setup development branch on Github 
  * Started using todo list on slack
  * Feeling that trello would have been a better option than Taiga due to not having a simple to do list 
    * We can still keep Taiga for the user stories 


##**Meeting 3:February 10**
We’re all going to meet for a full-day coding session on February 18th 

Tasks

* Ali: Start status report
* Nnamdi: Bring notification screen into app
  * Selendroid tutorial 
* Janac: Setup Heroku python server 
* Khalid: Start analysis report 
* Vedha: Be able to teach us about MongoDB 
  * Figure out what the DB needs to receive from the server
* Joe: Figure out how to start making a test case on CircleCI 


##**Meeting 2: January 27**

**Purpose of this meeting**

* Make any group decisions
* Address Liam’s email
* Decide between Mongodb and SQL
* Momenta
* Going with tabs & 3 dots because we don’t have that many screens
* Going for not the floating button
* Checkmarks for activity screens for bulk add and automatically shows each activity checked.

**Use Cases**

1. Login/Register - OAuth
2. Create activity
3. Display activities
4. Initial setup
5. Login activity time
6. View
7. Dashboard
8. Gamification
9. Analytics
10. Settings


##**Meeting 1: January 26**
###  To-Do (Jan 26- Feb 09)
* Setup everyone on Taiga, Slack, Android Studio
* Decide what we want to do for sprint 1 
* Final version of Project Definition
* Project Status Report
* Ali, Joe
* Get everyone on to the same Git repository
* Design dashboard screen
* Circle-CI 
* Full screen alarm 
