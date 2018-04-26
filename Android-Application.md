## Android Application

The Android Application has several key functionalities.
1. Connecting to WowWee
2. Learning Session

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



### Displaying a Child's Progress in the Graphs Page

Please see more information [here](https://github.com/priyakapadia/Vobot/wiki/Graphs-Page).