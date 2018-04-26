## Android Application

The Android Application has several key functionalities.
1. [Connecting to WowWee](https://github.com/priyakapadia/Vobot/wiki/Android-Application#connecting-to-wowwee-chip)
2. [Learning Session](https://github.com/priyakapadia/Vobot/wiki/Android-Application#learning-session)
3. [Scoring Words](https://github.com/priyakapadia/Vobot/wiki/Android-Application#scoring-words)
4. [Storing a Child's Progress in the Database](https://github.com/priyakapadia/Vobot/wiki/Android-Application#storing-a-childs-progress-in-the-database)
5. [Changing Settings for WowWee CHiP](https://github.com/priyakapadia/Vobot/wiki/Android-Application#changing-settings-for-wowwee-chip)
6. [Displaying a Child's Progress in the Graphs Page](https://github.com/priyakapadia/Vobot/wiki/Android-Application#displaying-a-childs-progress-in-the-graphs-page)

***
### Connecting to WowWee CHiP

WowWee CHiP connects to the Android Application using Bluetooth. The application is managed by the MainActivity class, and all other pages stem off as a fragment, thus maintaining connectivity of the robot.

### Learning Session

The learning session is the most important part of the application as it is used to teach autistic children. To begin a session, select the "Start Session" button. Following which, the program will:
1. Prompt the child for a model word that was selected in the spinner
2. Listen for the child's attempt
3. Score the child's attempt
4. Provide positive feedback using CHiP if the child was successful and moved up a level
5. Save the session information in the database

### Scoring Words

SpeechAce is used to score words, and also retrieve a model word prompt for the child. It is available here: speechace.com
SpeechAce uses neural networks and a lot of samples to compare and score words.

### Storing a Child's Progress in the Database

A child's information is stored using the parent's phone number. All communication between the Android Application and the Database is managed by the SQLHelper class. The application uses HTTP get/post to communicate with the Node.JS server.

### Changing Settings for WowWee CHiP

This page contains different settings for the Chip Robot. It shows: Back button, Detect Battery, Get Volume, Set Volume, Get Eye Brightness, Set Eye Brightness and Force Sleep. The back button returns the user to the menu page. Detect battery shows the current battery of the robot. The volume settings allows you to modify the volume coming from the robot (any number from 0-11). The eye brightness settings allow you to modify the eye color of the robot (any number from 0-255). Force sleep shuts down the robot, making it unusable until it is turned off and on again. 

### Displaying a Child's Progress in the Graphs Page

1) The spinner is a generic Android spinner that contains 185 entries (words) that were provided by our client. These words range from "again" to "zebra". The words are meant to be words that a child should have in their vocabulary. Words can be added or replaced by modifying the strings.xml file in the values folder. 

2) The graph is a line graph using Graphview ([Graphview](http://www.android-graphview.org/line-graph/). The x-axis contains the number of sessions, while the y-axis contains the score level. The data is pulled from the database anytime a new word is selected from the spinner, replacing the previous graph. The data is retreived using the phone number that was saved during the initial login page. The graph contains up to 100 entries (which can be changed in the code), and is scrollable on the x-axis.

This page also contains a back button that returns you to the menu page. 