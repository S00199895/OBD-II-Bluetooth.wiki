# Initial Research
 I began with a python library to investigate how OBD scanners functioned for programs. 
 
![image](https://user-images.githubusercontent.com/60254532/204623335-07dd72d1-b391-4bbf-bf3b-7b49636f6bd9.png)

 I discovered the first PID per group of commands for the OBD Scanner was a bit array.
 
![image](https://user-images.githubusercontent.com/60254532/204622757-680f0398-2771-46a6-814c-60e6c85c4875.png)
 
 When run, this command returns a bit array, each representing the next 20 commands, and whether the car being tested supported
them. 
 A 1 in the first position suggests that PID 01 is supported and will return a value when run itself.

# Week 14th - 20th November 2022
## 0.1.0 Test App
![image](https://user-images.githubusercontent.com/60254532/204619757-54d8c91e-8e4f-48a5-8a37-1acf31d7197e.png)
 
 I managed to connect the OBD Scanner to my phone using Bluetooth.
* The app is set up to read the RPM every few seconds.
* This will serve as the basis to the rest of my project

## 0.1.1 Firebase
Through Android Studio's integration with Google Firebase, I was able to push test data up to the Firestore database.
![image](https://user-images.githubusercontent.com/60254532/204620160-0c06f754-9e32-4d13-a293-cb709ca13d70.png)

 For future developments, I will have to consider how to store the data in such a way that it can be used in statistical analysis.

# Week 21st - 27th November 2022
This week I have focused on cleaning up the Main Activity in my project into cleaner methods to be called.

I have also added the MP Android Charts library. I will be using it in future to present the statistics to the user.

# Week 28th November - 4th December 2022
I managed to set up my application so that it collects the RPM data into a list until the connection to the OBD reader is lost.
 Then, it will format all of this data with their values and timestamps and push it to a Firestore database
 
![image](https://user-images.githubusercontent.com/60254532/205157818-f335da85-209a-46a1-8328-434b3ddcd473.png)

##  0.1.2 Firestore with Charts
 This push, I updated the logic for the firestore sending and receiving data.
 
![image](https://user-images.githubusercontent.com/60254532/205396135-34b39392-2265-42d5-bffe-155d50cf5cf8.png)

 * The app will keep RPM data in a list until the connection to the OBD scanner is lost.
 * The app will query the firestore database for RPM data, ordered by time ascending
 * This data is then charted and displayed to the user.
 This functionality will become setting the frequency of the lists to be displayed. I will have to implement constraints to retrieve the data from a day/week/month/etc. and calculate means for longer intervals. 
 
# Week 13th January - 20th January 2022 
 
##  implemented new repository structure 
 
For better efficiency with the Firestore Database, it was necessary to restructure the collection/document 
structure in Firestore. The data is now structured by documents of the date containg subcollections of each reading type. 
All data for that day is then stored within that collection. This makes it so that creating graphs by day or week will be 
simpler and a more efficient process. 
![image](https://user-images.githubusercontent.com/60254532/213262753-b4e5fb52-20e9-48c1-aa22-60e3c09f7b6c.png)

  