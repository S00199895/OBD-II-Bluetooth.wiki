# User Stories
1. **Users will be able to view the live readings of their car**  
For their chosen readings (i.e. RPM, Speed, Intake Pressure), these values can be refreshed on the screen.    

2. **Users will be able to view graphs and statistics about the readings**    
3. **Users will be able to set the frequency of these results (This week, this month, etc.)**    
For their chosen readings, graphs and charts will be generated. The graph to be viewed (Last week, Last Month, etc.) can be chosen from a dropdown by the user
     
4. **Users will be notified if their statistics are potentially damaging/inefficient**      
Users will get notifications and updates if their statistics being tracked are potentially bad for them (e.g. High RPM, Speeding)      

5. **Users will be rewarded for trying to correct their negative statistics**   
Similarly, users will be rewarded for keeping their statistics safe.    

6. **Users will be notified of readings that need to be checked**   
The OBD reader will output warnings that may trigger the CEL. <<research they goa way after a point?>> These will be displayed to the uswer as something that needs to be looked at     

7. **Users can choose which readings they want to see from the readings their car has access to**    
8. **Users will be notified of local speed limits and if they are conforming to them**   
Using Google’s Roads API can get the speed limit of a given area. This will be used in conjunction with the OBD-read speed and inform the user if they are over the speed limit.    

9. **Users will be able to see their location with roads on a live map**    
Also using Google Maps, the users will have a GPS-type interface along with the speed limit. Users will have important stats overlayed on this map.    
   
10. **Users can note ‘jobs’ that need to be done to their car**
11. **‘Jobs’ will be linked to OBD data read in and matched**
Users can enter their own notes on the maintenance of their car. If these problems are associated with a given OBD reading, the user will be informed of it

# Wireframes  
 
 
![image](https://user-images.githubusercontent.com/60254532/219107377-2ae113d4-d3ed-44c1-838c-593c2603ebe6.png) 
 
Stats Activity wireframe 
 
![image](https://user-images.githubusercontent.com/60254532/202769987-45a238fe-a2cb-4bb7-9e2c-10c09c1c3e93.png)  
* Chosen readings displayed  

![image](https://user-images.githubusercontent.com/60254532/202769780-834b1b21-3240-45f7-8b10-0d5bca4092b0.png)
  
* Warning for negative statistics
  

![image](https://user-images.githubusercontent.com/60254532/202769918-24c4841d-9910-4e34-8bb6-3d61bc397a27.png)
  
* Jobs listed, each can be clicked into for further details
--------------------------------------------------------------------  

![image](https://user-images.githubusercontent.com/60254532/202769663-3cb89148-73d3-415f-9f52-f2a79d69b57c.png)   
  
* Refuel linked to the fuel reading  

![image](https://user-images.githubusercontent.com/60254532/202769855-38b1911b-76d4-4f9a-b06e-c5a4afabfa9f.png)
  
* Charts and statistics for the chosen reading. Warning for negative statistics
