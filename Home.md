**Information about the application:**
_This application is a simple reservation app that can be used by restaurants to take a phone number and name, and then send a confirmation text to the chosen number, stating their reservation is ready. Due to legality issues, there is no set phone number OR restaurant logo, due to the fact that I’d rather not be sued for my entire life._

**Concepts:**
1.	**Label:** Used to state that this app is for a Reservation service (Topic 3)
2.	**Buttons: **(Topic 3)
- Take Reservation:
 Collects data from the user (name and phone number) and puts it into a file. The app will then take the data from the file and use it in the text message.
- Display Reservation
Displays Reservation within the UIView
-Send Confirmation Text
Sends a text message using the number from the Reservations field to the guest stating that their reservation is now ready

-Website
Shows the website of the restaurant, usually their menu (Using PDF for this, the website code will be in a comment)
3. **Tab Bar Controller:** Connects the Website tab to the main reservation tab (Topic 5)
4. **WebKit:** Allows the Restaurant to upload their own site in order to show the guest the menu as they walk in to make a reservation. I’m using the webpage for Seton Hill due to copyright laws. In this case, the restaurant would have the website open to their mobile ordering menu. (Topic 8)
5. **Text Fields:** Allows the worker to collect Last Name, Number of Guests, and Phone Number in order to create the reservation (Topic 3)
6. **Text View:** Allows the worker to show the last reservation submitted with the Text Fields (Topic 3)
7. **MessageUI:** Loops in with the Send Text button. Allows the worker to send a text message stating that their reservation is ready. The restaurant must hard-code their name within the statement (I didn’t add any due to copyright laws). (Remote Topic)
8. **FileManager:** I put this in so the worker can store and save reservations into an external document so they can see each and every guest and number, just in case if there was an issue with a reservation. (Remote Topic)
9. **Alert:** I added an alert to make the user know that there is no menu added at this time due to copyright laws. After the restaurant adds their menu, it will be removed. It’s a disclaimer so I won’t get sued. (Topic 5)
10. **Website class:** I added a second class so I can connect the two View Controllers with a Tab bar, as well as give functionality to the second View Controller (Topic 5)
11. **Various Images:** Have some fun! The restaurant can add their own logos where I have clipart placeholders at. All credits are given to the rightful owner, and I do not own any of the pictures. 
