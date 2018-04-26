## Welcome to the Vobot Wiki!

### Overview
Vobot is an application that delivers a system capable of assisting children with Autism Spectrum Disorder (ASD) in the development of their articulation and communication (i.e. verbal) skills.

Encouraging language acquisition is of the utmost importance because humans are constrained to a closing window of five years to obtain a firm understanding of a native language. Since 30-40% of children with ASD remain nonverbal, this raises the stakes drastically. At a glance, the project is able to deliver results through the help of an acoustic-based neural network, Android application, Amazon Web Services (AWS) cloud-based database, and a smart robot-dog WowWee CHiP.

Certain circumstances that shaped the design were our customer’s desires in the application user interface (UI) as well as the leveling and rewards system. The application UI was requested to be easy to use and friendly in case of parents who are not tech savvy as well as having a low number of bugs in order to maximize effectiveness of learning sessions. The particular leveling system implemented was specifically requested by our customer and is a technique called “progressive shaping of successive approximation” - whose usage by researchers in improving vocalizations in children with ASD is promising. As for the rewards system, we leveraged CHiP’s API to deploy a random dance or maneuver upon certain milestones in leveling. 

Highlights and special features of our project include a simple application UI, functional and relational database, alongside the scoring of unintelligible speech. The application UI simply requires a one-time input of a phone number to begin, and the rest of the application is straightforward in its menu layout (by requiring navigation as easy as one tap on the screen to proceed or go back) to further access learning sessions, progress reports, and settings. The database interacts with application in storing session number, words practiced, and subsequent scores to provide progress reports in the form of line graphs displaying a certain word’s score versus session number. The scoring of unintelligible speech will return a similarity score even for partial vocalizations (e.g., “ah”, “ba”, “che”) relative to a model vocalization that is a complete, intelligible vocalization. With the understanding of what we aim to achieve with this project, we can now explore a more in depth technical approach and step by step guide on how to install and run both the software and hardware package.

### Contents
1. [Installation and Setup](https://github.com/priyakapadia/Vobot/wiki/Installation-and-Setup)
2. [Android Application](https://github.com/priyakapadia/Vobot/wiki/Android-Application)

### License

Vobot is available under the Apache License, Version 2.0 license. See the [LICENSE.txt](https://github.com/priyakapadia/Vobot/blob/master/LICENSE) file for more info.

### Purchase Chip

CHIP is available for purchase here: https://wowwee.com/chip

![](https://github.com/priyakapadia/Vobot/blob/master/Images/CHIP.png)
