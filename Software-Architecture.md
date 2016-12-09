**Momenta Architecture**

In the early stages of Momenta’s development, it was decided that the application would be implemented with only a server connected database. The user would be able to sync data to their profiles whenever connected to the internet. This would allow users to sync data onto multiple devices. The original architecture of the application is as follows:

![alt text](https://s15.postimg.org/sq2wxobyz/Update_Arch1.png "Logo Title Text 1")

 Upon consulting with our customer, Professor Miguel Garzon, it was decided that a local database was also required. The local DB would allow users to save their data even without internet connection. The local DB would also allow locally saved data to be later pushed into the server database, where it would then update all devices connected to the user’s Momenta account. The updated application architecture can be seen below:

![alt text](https://s30.postimg.org/p23tc5g5d/Update_Arch2.png "Logo Title Text 2")

 Due to the complications of implementing and maintaining both the local and server databases, the team began looking into a third party software that would simplify the backend of Momenta. After researching available software, the group decided to re-implement the backend using Google Firebase, a software that allows the developers to maintain the database through an administer portal (More information on Google Firebase can be found in Wiki). The final version of Momenta’s architecture can be seen below:
 
![alt text](https://s30.postimg.org/u5hec9ygx/Update_Arch3.png "Logo Title Text 3")

