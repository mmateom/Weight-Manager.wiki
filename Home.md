# Weight Manager

This app is part of the [POSEIDON project](http://www.poseidon-project.org/), which intends to empower people with Down Syndrome with new tools to help them live more independently. 


## Why this app?

Adults with Down syndrome are more likely to be obese than their typically developed peers. It can be result of untreated hypothyroidism, but it can also be due to intake of too many calories in relation to the level of physical activity. There are many strategies to prevent it, such as lowering portion sizes or avoiding snacks, but the most effective strategy is to empower the users to monitor their own weight to learn how to control it. The aim of this project was to create a tool adapted to their needs which would allow them to control their weight and physical activity. The tool developed was a smartphone application based on activity monitoring using different sensors from the phone and external devices. It also combined specific notifications and reminders to help Down syndrome people live more independently. 

## General architecture and libraries used

The app provides a Body Area Network which gathers different information to help the user. This is composed by:
* Step sensor of the phone:
The app counts the steps of the user. The detecting mechanism varies according to the Android version. First, if phone has more than Android 4.4, the code will use the data provided directly from the steps sensor of the phone. If phone has less than Android 4.4, the accelerometer of the phone will be used and will pass values to an algorithm that aggregates the sensor values, finds the maximum and minimum, and if the difference is bigger than a value (which depends on the sensitivity setting) then it counts it as a step (see [this](https://github.com/bagilevi/android-pedometer/blob/master/src/name/bagi/levente/pedometer/StepDetector.java) and [this](http://download.intel.com/support/edison/sb/edison_nag_331192003.pdf) links). This algorithm was developed on a trial an error basis and it has been a standard in step detection in less than Android 4.4 versions.
There is a library called [aContextLib](https://github.com/deankramer/aContextLib), which is a library for context awareness oriented to Android and developed for the POSEIDON project, which provides an easy way to step detection. You can find a quick example on how to detect steps [here](https://github.com/mmateom/StepCounter/blob/master/app/src/main/java/mikel/pruebasensor/MainActivity.java).

* BLE heart rate monitor:
The app can be linked with a heart rate monitor to get a more accurate value of the calories burnt. To make the connection with the monitor and retrieve the value the same [aContextLib](https://github.com/deankramer/aContextLib) was used.
* Wi-Fi scale:
The app can connect to the Fitbit ARIA scale. For this, the user has to configure his Fitbit account. Fitbit provides an API for this and through an OAuth2.0 authentication method. To manage this, a library called [RxSocialConnect-Android](https://github.com/VictorAlbertos/RxSocialConnect-Android) has been used.
* Location sensor for weather data acquisition:
The app can throw notification based on weather data to encourage the user to exercise if it there is good weather or warning him not to exercise if there is bad weather. Weather data is retrieved using Google's new [Awareness API](https://developers.google.com/awareness/). This API can also be used in the future to add more context aware features to the app.

## Core functionalities:

### Register weight
Weight can be recorded manually or automatically in case of having a Fitbit ARIA scale.
The app gives feedback to the user telling him his current body shape (e.g. Your are on a good weight).

### Throw notifications and reminders
* Notifications based on weather data
* Notification to remind user to weigh
* Permanent notification so user has quick access to the app
* Notifications based on goals set by user

### View statistical information

* Show weight data on a graph and a table.
* Show steps record
* Give a summary of current body shape based on BMI and goal completion
### Track user's activity

* Track user’s activity. User can select between four activities: walk, run, cycle or dance.
* Steps, calories burnt, heart rate and exercise time are recorded.
* When a goal is completed, such as completing daily steps, the user will be congratulated.

### Customization functionalities
* User can create a profile with his/her age, gender, height, current weight and level of activity. This is currently used calculate the BMI and would be used to calculate a recommended daily calorie intake, based on Basal Metabolic Rate (BMR) and level of activity.
* Customise goals. Currently steps and daily calories burnt.
* Customise the ‘danger zones’ on the weight graph, as show in Image 6.
* Set a reminder at a specific time and frequency to remind user to weight. This will show a notification on the notification bar and phone will sound and vibrate.
* Export data by email. For example, to email weight data to physician.
* Manage weather notification preferences
* Connect the app to Fitbit account
* Add a BLE heart rate monitor
* Delete application data.





