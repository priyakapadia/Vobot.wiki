## Installation and Setup

There are three components to the project that require setup:
1. [Android App](https://github.com/priyakapadia/Vobot/wiki/Installation-and-Setup#android-app)
2. [CHiP Robot](https://github.com/priyakapadia/Vobot/wiki/Installation-and-Setup#chip-robot)
3. [Database](https://github.com/priyakapadia/Vobot/wiki/Installation-and-Setup#amazon-database)

***
### Android App

To get started with the Android App, clone the repository from github: https://github.com/priyakapadia/Vobot
You may do so by clicking “Download ZIP”, or copying the url and typing `git clone https:...` on terminal. To do the latter, github needs to be installed on the machine.

Next, download Android Studio and import the project that you have just cloned. (File → Import Project)
Once you import the project, Android Studio should give you an option to sync Gradle files on the top right. Run the program using the play button and select the device you’d like to upload your app onto. Open the app on your phone, and start playing.

It should be noted that in the Android app setup, the user needs to change the IP address and password of the database in utils/SQLHelper.java. The Speechace API key should be put into the Speechace URL in the file ScoreHelper.java/SpeechAce.java.

### CHiP Robot

As far as setting up the WowWee robot out of box, there are instructions that come from the manufacturer that aid in assembly and setup.

First you will want to find all the wheels and wheel guards and set them aside for assembly. One at a time, place a wheel face down  so the screw holes are facing up. Align the wheel guard with the holes and secure screws with a screwdriver. Place wheel on CHiP according to picture on the box and turn the wheel cap clockwise until you see the green indicator that it is secure. Repeat for all 4 wheels.

### Amazon Database

The database is hosted using Amazon Web Services. To get started with the creation and set-up of the database, create an AWS account and log into the console.
After logging into the AWS console, navigate to RDS. Click on launch DB instance, and select MySQL. 

Enter the following instance specifications. Create your own username and password to access the database. Save this information in a secure area. 

* License model: general-public-license
* DB Engine Version: mysql 5.6.39
* DB Instance Class: db.t2.micro
* Storage Type: General Purpose (SSD)
* Allocated Storage: 100GB
* DB Instance Identifier: vobot

Enter the following security specifications on the next page: 
* Virtual Private Cloud: Default VPC (vpc-1e8e9b66)
* Subnet Group: Default
* Public Accessibility: Yes
* Database name: Vobot
* Database Port: 3306
* DB parameter group: default.mysql.5.6
* Option group: default:mysql-5-6
* Backup Retention Period: 30 days

Click on Launch DB Instance. This will create your database instance. Next, navigate to EC2 on your AWS console. Click on Launch Instance and select Amazon Linux AMI 2017.09.1 (HVM), SSD Volume Type. Select General Purpose t2.micro as your instance type. Configure your security group to “All traffic” and set the source to 0.0.0.0/0. Click on launch instance. You will be prompted to download a private key pair file. Download this and save it in a secure location. Navigate to https://github.com/priyakapadia/Vobot/tree/shivani and download the server.js file. Open the code, and replace the connection configurations with your RDS connection configurations. 

Save the file. Navigate to the location where your private key pair from earlier is saved. Open terminal and type the following command: 
`scp -i “YOUR PRIVATE KEY PAIR NAME” /path/to/server.js/file  AWS EC2 instance `

Once finished, log into your EC2 instance through terminal. In order to find your appropriate command, navigate to the AWS EC2 console, select your EC2 instance, and click on connect. Copy the ssh command into terminal where your private key pair file is stored to login.

After logging into your EC2 instance, use the following instructions to download node.js in the instance: https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html
Next, run the following in terminal:
`npm init`
Running the above command will create a package.json file. Continue to click enter on your keyboard until you are prompted to exit the file. In order to run the database, run `node server.js` in terminal. This will launch the server and database, allowing the app to function properly. If you need to close the database at any time, Control-C on your keyboard will close the connection to the database. In order to logout of your EC2 instance, type logout into terminal. 

