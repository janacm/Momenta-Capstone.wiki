This section includes a numbered list of all the functional and nonfunctional requirements of the system, with a brief description for each requirement. 

**Non-Functional Requirement** 

1. The application shall undergo multi-level testing. (Automated UI testing; Automated code testing for both frontend and backend) 
1. The application shall maintain at least a 4 star rating on Google Play Store, once published
1. The application shall be coded in a fashion which allows developers to efficiently extend (Try to add another language)
1. The application shall allow for rapid scalability capabilities 

**Functional Requirements**

1. The application shall be used to keep track of time spent on activities logged by the user.
2. The application shall provide the user an opportunity during the onboarding process to enter a reminder interval which the application will use to take over the device’s screen upon the user’s consent at the end of the interval. The user can also modify the interval value in the Settings screen.
3. At the end of the interval, the application shall ask the user if they would like to log time spent during the interval on any of the ongoing activities present or if would like to create a new activity to log time in.
4. The application shall also present the user the option to come back at a later time, which would be the next iteration of the interval, if they so choose.
5. The new activity text field shall accept alphanumeric and special characters and has a length of 150 characters.
6. The application shall allow the user to create multiple activities at once in bulk.
7. New activities entered into the application become listed under the “Ongoing activities” section of the Log screen.
8. The application shall wrap the name of an ongoing activity if the name cannot be displayed on a single line.
9. There shall be up to 20 ongoing activities listed at the same time in the Log screen.
10. The application shall allow the user to delete an activity.
11. The application provides the user the ability to undo deleted activities.
12. The application shall allow the user to complete an activity. This will send the activity to a list of completed activities which are displayed in the Completed screen of the application.
13. Activities in the Completed screen can be sent back to the Log screen.
14. The application shall allow the user to navigate through the multiple screens using tabbed navigation.
15. The application shall allow the user to update their personal information, i.e. their name, email address, and profile picture from the Settings screen.
16. The application shall allow the user to view statistics and trends extracted from their habits. if the user permits for the gathering of these statistics. This information would be displayed in the Trends screen.
17. The application shall allow the user to view the Awards screen, which shows badges reflecting their progress. 
18. The application shall allow users to upload data to their local devices when the user is not connected to the internet. 
19. The application shall upload local information to the server database once the user’s device has connected to the internet.

**Design and Build Plan**
*      Use Espresso UI testing
*      Use Circle-CI continuous integration
*      Ensure that only tested software is deployed, by using continuous deployment software 
*                  i.e. Heroku and Circle-CI
*      Use localization techniques as specified in the Android Studio documentation. 
*      Use cloud technologies which allow for easy scalability, i.e. MongoDB, Heroku, AWS etc.

**Test Plan**
*      View successful test cases on Espresso UI
*      View successful test cases on Circle-CI
*      Check the rating on the Google Play store
*      Try to add another language
*      Can be tested once there is a large user base
