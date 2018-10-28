### SUBMITTED BY

### Team : 9-2

### Member 1 :Bhargavi Saipoojitha Chennupati

Class id : 6

### Member 2 :Naga Bindu Madamanchi

Class id : 32

**PART-I**

**OBJECTIVE:**

To create an android application with Login and Register functionality using firebase authentication and also to implemet the following Activities and Features.

*  To use Machine Learning API in Home Activity( We have used Flash Light feature using  GoogleML API)

*  Include any of the smart phone hardware features like Sensors/Camera/Media/Connectivity/Maps etc.

**Project Description for Part -I (Android Application) :**

We have created this project in Android Studio with name "Android Application'. We have created the java classes for Login Activity, Register Activity, HomePage Activity, Camera Activity and FlashLight Activities.

* LoginActivity class which contains code for Login functionality. Code is as follows :

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/LoginActivity.PNG?raw=true)

From the screenshots we could also see that we have written code for error messages and validation messages in LoginActivity class accordingly. Once user login into the application, after validating the credentials will be navigated to HomePage which contains camera and Flash Light features along with SignOut Option.

* RegisterActivity class which contains code for Login functionality. Code is as follows :

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/RegisterActivityclass%20code.PNG?raw=true)

Here also we have kept validation message that email and password fields should not be empty. And the RegisterActivity page also will navigate to HomePage once user registers for the application.

* HomePageActivity class which contains code for Camera, FlashLight and Signout functionalities. Code is as follows :

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/HomeActivity%20code.PNG?raw=true)

* CameraActivity class which contains code for Camera functionality. Code is as follows :

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/Cameracode1.PNG?raw=true)

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/cameracode2.PNG?raw=true)

* FlashLightActivity class contains code for FlashLight Activity. code is as follows :

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/FlashLight%20code1.PNG?raw=true)

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/flashlight%20Code2.PNG?raw=true)

We have also created our Project in firebase to generate keys. we have created our app in firebase by giving the package page of our project. Based on that we have keys generated into google-services.json file,which we have downloaded and copied into our android project.

We have also added the dependencies from firebase into our android code.

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/Firebase%20dependencies.PNG?raw=true)

These are the depencies that we have added in gradle from firebase :

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/dependenciesingradle.PNG?raw=true)

And these are the access permissions that we have added in manifeset.xml file.

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/camera%20access%20permissions%20code.PNG?raw=true)

**Output Screenshots: **

**Login Page:**

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/LoginOutput.PNG?raw=true)

**Home Page: **

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/Homepage.PNG?raw=true)

**Camera Functionality :**

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/CameraOutput.PNG?raw=true)

**Flash Light Functionality :**

![](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/blob/master/Lab%20Assignment%20-%202/Documentation/Flashlightoutput.PNG?raw=true)

Functionality for signout is shown in video.


**GitHub URL :**

[GitHub URL for Part - 1](https://github.com/BinduMadamanchi/CS5551_team9-2_labassignments/tree/master/Lab%20Assignment%20-%202)

**Video Link for Part -1 :**

[Part - I Android Application Video](https://drive.google.com/drive/folders/1TCzwr7bMFTuO4pRt_m6XLAzyxR-kPJMN?usp=sharing)


## ### PART II:

TASK:

Create an ionic application having

1.A Main page

2.Testing

3.Plugin 

4.Performance

### Code Screenshots:

Here first we are creating a login and register pages.
If the user already has an account he can successfully login, otherwise they have to register to login.

### Code screenshots for login page
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.49.06%20PM.png?raw=true)

![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.49.15%20PM.png?raw=true)

### Code Screenshot for Register Page
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.52.55%20PM.png?raw=true)

### Code Screenshot for FourSquare API

Here we have used Four Square API.
The FourSquare API provides real time access to places, user-specific locations.It also provides location based experiences with diverse information about venues, users and check-ins.
For this this assignment we use the Foursquare API to extract the places requested by the user.
To access the FourSquare API first we have to create an account.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.42.35%20PM.png?raw=true)

![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.32.22%20PM.png?raw=true)

### Code Screenshots for Barcode Detector
We have also used barcode detector.
The user has to either scan or enter the barcode value.
When the user enters the bar code value it generates the values associated with the barcode.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.31.41%20PM.png?raw=true)

![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.31.33%20PM.png?raw=true)

### Output Screenshots : 
### Output Screenshot for Login Page
The login page consists of username and password fields.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.29.57%20PM.png?raw=true)

The user has to enter the username and password in those corresponding fields.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.29.52%20PM.png?raw=true)

If the username and password credentials are valid then it displays a alert message saying login succeesfull.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.30.45%20PM.png?raw=true)

If the credentials are not valid then it displays an alert message saying incorrect username or password.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.31.10%20PM.png?raw=true)

### Code Screenshots for Register page
The Register page consists of First name, Last name,Email Id,Password,Confirm password attributes.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.30.01%20PM.png?raw=true)

Here the user has to enter all those fields to register successfully.

![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.30.30%20PM.png?raw=true)

### Output Screenshots for FourSquare API

This page consists of two text fields city and search keyword.
The search keyword can be anything like school, hotel etc..
The user has to enter those fields.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.29.15%20PM.png?raw=true)

Here the user enters the search keyword as school and city name as kansas city.
It displays the schools in the kansas city along with the location of the schools.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.29.30%20PM.png?raw=true)

![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.29.36%20PM.png?raw=true)



### Screenshots for Barcode Detector
We have also used the barcode detector.
The user had to enter the barcode value.
When the user enters the barcode value it displays the details associated with the barcode value.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%207.28.22%20PM%202.png?raw=true)

When the user enters the barcode value, it displays the name of the item, price and description of the item.
![](https://github.com/bhargavi1411/cs551_team_labassignments/blob/master/ionic%20documentation/Screen%20Shot%202018-10-27%20at%206.29.10%20PM.png?raw=true)

**Conclusion :**

We have learnt how to create some sample web applications using Ionic and Android along with how to connect to database using firebase for authentication.

**Youtube Link for Part-2 (Ionic Part) :**

Ionic Video Link:https://youtu.be/9_MSJWvWpYA

**References :**

* https://www.youtube.com/watch?v=T0273WiUQPI&feature=youtu.be
* https://www.youtube.com/watch?v=VFS-wfz9Nb4&t=194s
* ICP -7