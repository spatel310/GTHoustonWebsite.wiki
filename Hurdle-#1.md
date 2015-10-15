Because there may not always be someone on the alumni council who is comfortable with coding, we want to minimize the amount of content that needs to be manually updated in the HTML. 

The Events section of the website is particularly convoluted, and manually updating this section of the HTML with events would not be sustainable if this website needed to be handed off to other officers later. So the goal is to have the website pull events from google calendar. 

This is our approach:
1) Create a javascript skeleton to populate the correctly structured nested HTML blocks necessary to display a new event. 
2) Connect to Google Maps and pull basic information: name, description, time, photo, category
3) Create a for loop to populate a fixed number of events on the website using #1 and #2

Sounds simple, right? 