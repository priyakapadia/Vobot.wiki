## Android Application

The Android Application has several key functionalities.
1. Connecting to WowWee
2. Learning Session


### Connecting to WowWee CHiP

Bluetooth
Managed by MainActivity class. Everything stems off as a fragment which maintains connectivity.
Stored in a list of connected robots.

### Learning Session

To begin a session, select the "Start Session" button. Following which, the program will:
1. 
2. 

### Scoring Words

SpeechAce

### Storing a Child's Progress in the Database

Stored using phone number.
Managed by SQLHelper
Database schema

### Displaying the Child's Progress in the Graphs Page

Per word
Dynamically sizes to show scores per session

### Changing Settings for WowWee CHiP