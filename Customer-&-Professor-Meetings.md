##Customer Meeting 8: April 6



##Customer Meeting 7: March 30



##Customer Meeting 6:March 23



##Professor Meeting 3: March 23



##Customer Meeting 5: Marc 16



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

* Scrum Notes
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

##Professor Meeting 2: March 3

* Liam's questions
  * Has everyone checked in code? Yes
    * Make sure everyone is engaged
* Our Questions/Concerns
  * Analysis report repetitive
    * Current status of mockup
    * Screenshots of the real user interface
  * If something is in status report
  * Better to have UI screenshots rather than drawings
  * Professor really want to see that you put hard thought into test data
    * What does a day in the life of miguel really look like
    * Very specific details
  * Link screenshots with real data
  * Hello world ping from android to db
  * Real milestone is when we have something that can release to the customer
    * "Try this miguel, but don't touch that, that or that. And all of its "
    * Persistency shouldn't wait any longer, neither shouldn't
  * Be more focused on what is measurable progress
    * When you got it wrapped up as a whole instead of parts
  * Always have a demo and ability to walk through the demo
  * Technical Advice
    * Building your network and identify your resources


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

##Professor Meeting 1: February 4

**How Should we License our Software?**

* Open source
  * Pros
    * Employers can see it
      * We can start it off as an open-source
      * How sustainable it will be, maintability
      * GPL
        * We only want it to be open source for free,
        * You can only use our GPL software if the rest of it is free
      * Open-source MIT
        * We think we get more value out of it being open source right now
        * If at the end of the project we want it to to be a commerical venture then we can
        * We can have both MIT and GPL
        * (keep under impact assessment)
    * Already set up
    * Its free
  * Cons
    * Anyone can use the code
    * More complicated revenue model
* Closed Source
  * Pros
    * Easier revenue model
    * Privacy, so we're safe from people stealing our idea
  * Cons
    * Have to pay for repos (84$/year)
    * Might have to pay for CIRCLE-CI as well
    * Employers can't see our code
       * Solution: We could just bring a portfolio
* Github Student Pack
  * We're waiting on a response
  * We can test it out on Circle-CI

* Options
  * We could put the app up for
  * Because we said that there is
  * We could buy shares at the end
* For the purposes of our impact
  * Right now its an MIT license amongst ourselves, but we're gonna keep it private
  * By the end of it we will turn it into a commerical entity, and then bid for shares in the company
  * Create a 1000 shares in the company, and 500 each
    * Shares per month of work
    * Shares for commission
* Don't spend too much time thinking about this at the end of the year
  * We just need to acknoledgement that we intend to create a commerical venture product at the end, and we all agreed to keep it confidential, and we all have a chance at the end of the year to have a discussion at the end about ownership
* The only mistake we can make now in our careers is being afraid of making mistakes
  * Try out things, and who cares if it doesn't work out
  * We craftily cut Miguel out of the startup but we could change our mind about this later on
  * "We're going to share equally for now" with no promises about how it will be shared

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


