### Displaying Child's Data

The graph's page is broken into two components: 
1. The spinner
2. The graph containing the data

1) The spinner is a generic Android spinner that contains 185 entries (words) that were provided by our client. These words range from "again" to "zebra". The words are meant to be words that a child should have in their vocabulary. Words can be added or replaced by modifying the strings.xml file in the values folder. 

2) The graph is a line graph using Graphview ([Graphview](http://www.android-graphview.org/line-graph/). The x-axis contains the number of sessions, while the y-axis contains the score level. The data is pulled from the database anytime a new word is selected from the spinner, replacing the previous graph. The data is retreived using the phone number that was saved during the initial login page. The graph contains up to 100 entries (which can be changed in the code), and is scrollable on the x-axis.

This page also contains a back button that returns you to the menu page. 