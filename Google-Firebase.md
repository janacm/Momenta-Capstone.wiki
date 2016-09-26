## Google Firebase Realtime Database

Firebase RT DB is a third party software owned by Google. The software simulates a local and network Database and saves data into a cloud DB. Firebase stores its data as a JSON file and allows for data input through both mobile and web applications. The data obtained from the application syncs in real time to the admin interface, where the admin can add, remove, and update data. 

Reasons for switching:
-	Offline capabilities: Prior to implementing firebase for our mobile application, we had implemented both local and network DB in order for users to input data even without network connection. The implementation had quite a few bugs and the maintenance of the files was time consuming. Firebase comes with a cloud server and allows the application to store data even when the user is offline. Once the user regains connection to a network, the stored data gets pushed into the cloud, where the user data is updated.
-	Realtime Synchronization: Prior to Firebase, our application used HTTP requests to push data into the database. Firebase uses data synchronization, which syncs new data into the database very quickly. 

Implementation

1.	The first step in implementing Google Firebase on Android Studio is to add the dependency to the build.gradle file. This remote binary dependency can be found in the build.gradle file of the app lines 55-58.
1.	The second step in the implementation is to reference where you want firebase to write data to your database. This is done by retrieving an instance of the database using the getInstance() method. Once the reference is retrieved, the desired data is written to the referenced instance using a set method. An example of this can be found at line 205 of the AddNewTaskActivity Java class.
1.	The final step of the implementation of Firebase is to configure real time updates. This is done by adding a ValueEventListener, which listens for any updates in the DB and updates the administrative portal within milliseconds. An example of the use of the ValueEventListener can be found at lines 101-113 of the MainActivity Java file.
