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
 
# Week 13th January - 20th January 2023 
 
##  implemented new repository structure 
 
For better efficiency with the Firestore Database, it was necessary to restructure the collection/document 
structure in Firestore. The data is now structured by documents of the date containg subcollections of each reading type. 
All data for that day is then stored within that collection. This makes it so that creating graphs by day or week will be 
simpler and a more efficient process. 
![image](https://user-images.githubusercontent.com/60254532/213262753-b4e5fb52-20e9-48c1-aa22-60e3c09f7b6c.png)
 
## 0.1.3 - implemented day/week/month intervals 
 
For 0.1.3, I implemented time intervals for the graphs so that users can see their RPM on a daily, weekly, or monthly period. 
![image](https://user-images.githubusercontent.com/60254532/213764319-346b44c2-0ec3-405d-91f4-79bf3df3a685.png) 
 
This involved using the previously integrated new repository structure. It needed to be altered further to use Firestore's 
Timestamp data type. Instead of storing a String of the date, it was necessary to change this to a date that could be queried 
by greater than or equal to a date - only retrieving the time period needed. 
 ![image](https://user-images.githubusercontent.com/60254532/213764100-9ff4280d-3f6d-4557-986e-4e4ba09d65a1.png) 
 

For this to be achievable, I had to put a timestamp at the document level for a day alongside the collections of the reading types. 
I found that these documents were 'Non-existent Ancestor documents', meaning they were only in place for the path's sake and could 
not have fields themselves until set. 
This structure means to query by date, I will not have to go all the way down to the document level of the readings to retrieve dates.
 
# Week 21st January - 28th January 2023 
 
## 0.2.0 - implemented multi-threading 
 
 For the application's needs, it is essential many readings can be obtained and displayed from the OBD 2 scanner at once.
To do this, it was necessary to implement multi-threading.
 
![image](https://user-images.githubusercontent.com/60254532/216377804-eaad1121-b6de-497a-8ae4-ce7ca2c696e5.png)

 
Multi-threading in applications makees it so that there are multiple threads of execution running simultaneously. In Java, I used
the Executor class to run the RPM and Speed readings at once. As before, once the conenction is broken to the OBD 2 device, each of these executions do their own separate reads and writes to Firestore. 
 
I opted to use the Executor class over the Thread class in Java. Though both create multiple threads of execution, the Executor class can be used with one class, whereas the Thread class must be extended by one class. This would mean I would require two classes for two threads. As I want to create one generic method for reading OBD 2 codes that can be passed different parameters, the Executor class makes more sense for my use case.
 
# Week 2nd February - 8th February 2023 
 
## 0.2.1 - added 'jobs' notes functionality
 
 This update adds notes functionality for the Jobs user stories. In future, these jobs will be linked to CEL warnings from the OBD 2 scanner.
 
![image](https://user-images.githubusercontent.com/60254532/216837267-410830db-0f29-4bb4-9eab-b16ae0e0e064.png) 
 
![image](https://user-images.githubusercontent.com/60254532/216837296-bde687e8-f572-41ea-ab7e-04977635abb9.png) 
 
 
 * Jobs can be added with fields of title and content.
 * The timestamp field is set automatically in the constructor.
 * The full list of jobs is shown in a list view. These will be filtered in future updates.
 * Jobs can be edited and saved again over the original.
 * The notes use the SharedPreferences class in Java, using the local storage of the device to persist the notes. 
 
# Week 9th February - 15th February 2023 
 
## 0.2.2 - added get DTC faults functionality 
 
![image](https://user-images.githubusercontent.com/60254532/218273521-0cb9829b-96b7-47c9-a903-8d62d6c82bf5.png)
 
This update adds the functionality to retrieve the Diagnostic trouble codes present in the car and show them in the
format above as well as fixing an issue with the Jobs shared preferences. They will not be displayed to the user as yet, but in future updates they will be linked to the Jobs
activity. 
 
This functionality was not possible using the Java API I was using before this point. On GitHub I was able to find 
another API based off of the API I was using that could retrieve the Diagnostic Trouble Codes. I will consider in 
future updates whether to fully migrate to the new API for the reading commands. 
 
## implemented Stats Activity layout 
 
In preparation for the statistics screen, to get an idea of what I wasnted to display, I created a wireframe for the screen including two graphs and two statistics. I will expand on this as the project progresses and I have access to more functionality through APIs. 
 
Wireframe            |  Layout
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/60254532/219122255-ce69a72c-0e92-488a-960d-5578b54b547f.png)  |  ![image](https://user-images.githubusercontent.com/60254532/219122486-0d7826e2-37bf-4225-a95e-370b79dc2bda.png)
 
I also set up the Roads API project on the Google Cloud Platform. The next step will be to implement this in  the app in real time to retrieve local speed limits. 
 
## 0.2.3 - implemented job linkage with DTCs 
 
![image](https://user-images.githubusercontent.com/60254532/219974542-6d219445-89f9-431b-8dd3-1e6dd57a9c36.png)
![image](https://user-images.githubusercontent.com/60254532/219974565-ccafb166-0c51-410d-9189-5faa888f338f.png)
  
This update follows on from 0.2.2 in linking the jobs to the DTCs retrieved. Once a similar job title is entered in, the application will search in the fault codes to find a potential match. The user will then be prompted to 'link' the two jobs. The fault code will then be added to the description. 
 
In this update, the DTCs are displayed above the jobs. Currently, the DTCs and jobs are being passed with the Intent object to the EditJob Activity. This may be changed in the future into using fragments for convenience and a cleaner design. 
 
# Week 16th February - 22nd February 2023 
 
## 0.2.4 - implemented EmuService 
 
This update worked on the emulator service for the OBD II readings. For convenience and demonstration's sake, it was necessary to implement some form of an emulator for the OBD II readings. The car used in this project did not yield many readings to choose from. I am adapting to this problem by the implementation of the new class EmuService. 
 
This update changed the structure of the readings to be based on a service layer. Methods for retrieving speed and RPM will go through the OBD II library in the newly created OBDService class if the global variable emu is set to false. If true, the emulated readings are returned from the EmuService. Both speed and RPM's emulated readings are based in the Random class from Java. The diagnostic trouble codes are retrieved as a hard-coded array of fault codes in the same format as before. In a future update I will implement fuel to this emulation. 
 
## implemented Fuel emulation 
 
This update adds fuel to previously implemented EmuService (0.2.4). The fuel variable is based on a stopwatch created for this update. 
Having researched my own car's Miles per Gallon or Specific Fuel Consumption (SFC) for a reasonably accurate emulation of fuel usage, the car will use 1 litre of fuel per 21 minutes with the speed emulation set between 50 and 80 kilometres per hour. This will then be wrote and read using the Shared Preferences class and persisted for when the app is opened again. The car being emulated has a fuel capacity of 45 litres and the variable will be based off of this. 
 
# Week 2nd March - 8th March 2023
 
## implemented job severity 

Checkboxes             |  Coloured importance levels
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/60254532/223406499-173c201c-6f90-436a-8ce1-46d90ba1fa8a.png)  |  ![image](https://user-images.githubusercontent.com/60254532/223406565-fa569539-809f-4e32-88de-3cc892c86ae1.png) 


 
This update adds the functionalty of job importance/severity to the class and the interface. Inside the ListView, users can see the severity colour-coded in a list. Future updates will add an onscreen sort for severity and alphabetical. I have opted for the onscreen sort for persistent buttons as opposed to transient  as there are only two buttons. This update also adds the check boxes for the fault codes within the edit job activity. This will replace the job linkage text match from earlier updates. 
 
## 0.2.5 - added skeumorphic speed limits + functionality 
 
Over the Speed Limit       |  Coloured importance levels
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/60254532/223839935-06729f70-ef6e-4651-8605-8001ed15062b.png)   |  ![image](https://user-images.githubusercontent.com/60254532/223839998-e9e7a047-0935-4338-8118-b944e29959f3.png)
 
This update adds the aforementioned check boxes to replace the job linkage text match, but more importantly, it adds speed limit functionality. Due to cost restrictions, it will not be feasible for this project to use a mapping API such as Google's Roads API or HERE to retrieve the speed of the area using the user's live location. The speed limits for these purposes will be emulated. The service will cycle through the most common speed limits, displaying them on the screen clearly, at a 10 second interval and alert the user with a Toast message and a vibrate that they are over the speed limit. I opted for a less heavy vibrate so as to not distract the user from driving in this scenario. 
 
I opted to the change the colour from green to yellow from the last update as green suggests that is not important. Though it is set to 'Low' importance, yellow suggests more of a warning to the user than green suggesting it is safe. 
 
# Week 9th March - 15th March 2023 
 
## 0.2.6 - Jobs screen 
 
Jobs screen       |  Edit jobs screen
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/60254532/224551758-1e0019d6-d542-421f-bd38-22c2afb5fc43.png)   |  ![image](https://user-images.githubusercontent.com/60254532/224551778-178cdd9c-6005-4cec-98af-ac768698cf36.png) 
 
This update adds perceivablity and a sorting feature to the two job related screens. Jobs can now be sorted by importance and alphabetically ascending and descending. Textviews were added for perceivability, as well as placeholder 'hint' text in the edit screen. Affordance and confirmation features such as a back to jobs function will have to be implemented as well as an 'X jobs selected' for the edit jobs screen. Hints and help buttons may be added for final versions of this screen. 
 
# Week 16th March - 22nd March 2023 
 
## 0.2.7 - implementing fuel screen 
 
Fuel screen       |  Resolved Jobs
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/60254532/226195279-46baf29e-369e-474d-bd65-f17bea80db0b.png)   |  ![image](https://user-images.githubusercontent.com/60254532/226195452-acc1ebe5-8c99-4047-a700-984c386bead0.png) 
 
This update and the previous "implemented resolved jobs" update add the new Fuel screen and resolved jobs tab respectively. The Resolved/Active Jobs had to be implemented using Fragments, Tabbed Views and ViewPager. The Tabbed view controlled the ViewPager with showed the Fragment in use. Fragments in Android development refer to responsive screens that can be reused and put inside an Activity, which I use for each of my screens. Fragments are a new alternative to Activities for screens and viewws such as this, though they can be more difficult to implement. A similar tabbed view will be implemented for the applciation's main navigation. 
 
The new Fuel screen adds a new bar chart showing Fuel usage over the last 7 days. This data is being stored locally from logic inside of the Main Activity. The distance is calculated from the Emulated Speed and a timer showing the trip distance. Having the car's estimated fuel consumption, the fuel can be manipulated accurately based on the Emulated values. This data gets passed into the Fuel Activity for further processing, and to be displayed on the graph. Above the graph, the Average fuel efficiency for the week as well as the Total distance travelled is shown to the user. The top of the page will have an indicator in future updates after boundaries for these indicators have been decided. 
 
# Week 23rd March - 29th March 2023 

## implemented LinkedBlockingQueue 
 
![image](https://user-images.githubusercontent.com/60254532/231187351-865bf607-2f34-4f34-9015-583eb79dd5b9.png)
 
The LinkedBlockingQueue structure in Java allows for a Collection with a maximum capacity. The queue can be polled, to remove the head, and offered to append onto the tail. This queue structure allows for my implementation of the last 7 days of fuel data. The Main Activity contains the logic to deal with different queue lengths, and manipulate it as such. Once the queue reaches its max capacity of 7, the oldest will be removed and the new day will be offered. This simulates the 7 day cycles that the app displays. 
 
# Week 30th March - 5th April 
 
## 0.3.0 - implemented main navigation 
 
![image](https://user-images.githubusercontent.com/60254532/231188786-dafafc9f-0567-4da4-a628-de21612c7fb7.png)
 
Up to this point in the development, it was only possible to navigate from the home screen to any of the others and back. This update allows users to navigate through any of the pages freely. This was achieved through the Intent class, as this application is structured by different Activity classes. The fault codes and SFC collections must be passed to the other screens to maintain the functionality no matter what screen is navigated to. 
 
# Week 6th April - 12th April 
 
## 0.3.1 - implemented value efficiency checks 
 
Fuel screen       |  Stats Screen
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/60254532/231190207-443f9f96-7bfd-40e3-a2fc-a289b3097e38.png)   |  ![image](https://user-images.githubusercontent.com/60254532/231190267-bd6a98f9-1cfb-4871-a07f-e256c7ef5930.png)
 
This update adds the threshold checks for the user's data. The intended purpose of this application is for drivers to improve their habits and in turn, their car's health. Within the fuel screen, users are now immediately shown through colour coded messages what their general fuel efficiency is. And in the stats screen, users are warned if their RPM or Speed are too high, and how they should correct both. Users are also shown a horizontal red line across the stats screen graphs to give them a visual representation of their high readings. 
 
## 0.4.0 - styling and fixes 
 
This update adds styling to the app per a colour scheme I decided for best contrast and usability in the app. The added tutorial modal pop-up informs the user on features that may be useful to them throughout the app as well as an overview of the app's functionality.
 
## 0.4.1 - Instrumented tests 
 
Instrumented tests in Android Studio are akin to workflow tests where the interface can be accessed for the test. I considered unit testing at first, but using Espresso and Android Testx frameworks for Instrumented tests allowed for more in-depth testing.