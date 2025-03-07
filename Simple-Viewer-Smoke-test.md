
**_In progress_**



[3 Functional Testing](#3-functional-testing)

[3.1 Logging In](#3.1-logging-in)

[3.1.1 First Time Login](#3.1.1-first-time-login)

[3.1.2 Regular Login-Initial state](#3.1.2-regular-login-initial-state)

[3.1.3 Regular Login-My favorite places Log In](#3.1.3-regular-login-my-favorite-places-log-in)

[3.1.4 Regular Login-Type a location Log In](#3.1.4-regular-login-type-a-location-log-in)

[3.1.5 Regular Login-Grid Selector Combo](#3.1.5-regular-login-grid-selector-combo)

[3.1.6 Login Page Web Content](#3.1.6-login-page-web-content)

[3.1.7 MotD Functionality](#3.1.7-motd-functionality)

[3.1.8SLurl Testing In Viewer](#3.1.8-slurl-testing-in-viewer)





## **3 Functional Testing** 	 {#3-functional-testing}

###  **3.1 Logging In** {#3.1-logging-in}

####  **3.1.1 First Time Login** {#3.1.1-first-time-login}

1. Run the viewer with the following command line argument:  “--set FirstLoginThisInstall True”.  
2. You can enter a username into the username field.  
3. You can enter a password into the password field and the characters are replaced by asterisks.  
4. When the username **or** password fields are empty, the Log In button is disabled.  
5. When the username field and the password fields are not empty, the Log In button is enabled.  
6. Resizing the login window causes the content to realign itself properly. If the login window is very small you may not see all the content \- the images won’t scale for example \- but that is acceptable.  
7. Entering a valid username and invalid password then pressing the Log In button starts the login process then returns to the same screen with an error message.  
8. Entering an invalid username and valid password then pressing the Log In button starts the login process then returns to the same screen with an error message.  
9. Entering a valid username and valid password then pressing the Log In button logs you in as normal

####  **3.1.2 Regular Login-Initial state** {#3.1.2-regular-login-initial-state}

1. You can enter a username into the username field.  
2. You can enter a password into the password field and the characters are replaced by asterisks.  
3. When the username **or** password fields are empty, the Log In button is disabled.  
4. When the username **or** password fields are NOT empty, the Log In button is enabled.  
5. The Login location field and dropdown arrow are visible and the field says "My last location"  
6. Resizing the login window causes the content to realign itself properly. If the login window is very small you may not see all the content \- the images won’t scale for example \- but that is acceptable.

#### **3.1.3 Regular Login-My favorite places Log In** {#3.1.3-regular-login-my-favorite-places-log-in}

1. The default state is now set to show favorites at the login page. This can still be turned off via preferences after Log In.  
2. The initial state after starting the viewer displays the label “My last location”.  
3. Opening the menu reveals options for “My home” and any favorites you have set (you have to have logged in once to get these).  
4. Selecting “My home” and logging in, takes you to your home region and location when you log in.  
5. Selecting a favorite and logging in, takes you to the correct region and location.

#### **3.1.4 Regular Login-Type a location Log In** {#3.1.4-regular-login-type-a-location-log-in}

1. The initial state after starting the viewer displays a filled edit field.  
2. With this default selected, the Login button is enabled  
3. Entering a region name/location and logging in, takes you to that region and location (if that region allows you to teleport anywhere \- not always the case)

#### **3.1.5 Regular Login-Grid Selector Combo** {#3.1.5-regular-login-grid-selector-combo}

1. Open the preferences panel and from the Advanced tab, confirm that checking and unchecking “Show Grid Selection at login” does the correct thing.  
2. Turn the grid selector on and verify:  
   1. Changing the selection to the beta grid (Aditi) changes the contents of the web page and this now displays beta-grid specific content  
   2. Log in to a region on the beta grid and verify you arrive at the correct region and location

#### **3.1.6 Login Page Web Content** {#3.1.6-login-page-web-content}

1. Login web page loads.  
2. It contains information about upcoming events, blogs, destinations, hot locations, grid status.  
3. You are able to scroll/filter lists of events, blogs, destinations.  
4. Click any blog link opens a web window with blog content.  
5. Clicking the links in the blog page opens new pages in new desktop browser windows.  
6. Verify you can close floater by ESC, mouse click outside of the floater, or by clicking on “x” button.  
7. Select a destination from the “Editor’s Picks” section (large box, top left) and move your mouse over it. Click the image then press the “Visit this location” button and confirm you log in at the correct location. Try several destinations.  
8. Do the same for the “Featured Events”.  
9. Do the same for the “Editors’ Picks”.  
10. Do the same for the “Recently Added”.  
11. Do the same for the “What’s Hot Now” section.  
    

####  **3.1.7 MotD Functionality** {#3.1.7-motd-functionality}

1. Open the Viewer and log in  
2. On the loading screen wait for the MoTD to appear and click the link  
   * **Verify** that the link can be clicked and that it takes you to the correct webpage

#### **3.1.8 SLurl Testing In Viewer** {#3.1.8-slurl-testing-in-viewer}

1. In the viewer type into chat [http://secondlife.com/destinations?lang=en-US](http://secondlife.com/destinations?lang=en-US)  
2. Click the link and confirm it load in the internal browser  
   1. You may need to log in if you have not previously  
3. A main destination should show on the page. **Click View this Destination.**    
4. Press Teleport.  
5. **Verify** place profile pops up with information about the destination  
6. Press Teleport in this window  
7. **Verify** you arrive at the destination

---


####  **3.4.5 My Inventory** {#3.4.5-my-inventory}

1. Click the My Inventory icon on the left side toolbar  (looks like a suitcase)  
   1. **Verify** that the Inventory window is opened  
   2. **Verify** that the three tabs My Inventory, Recent and Worn are visible and when selected display the correct page  
2. Click the ' \+ ' icon on the bottom of the panel  
3. Select upload image and follow directions to upload the 2048x2048.png image from [BUG-230382](https://jira.secondlife.com/browse/BUG-230382)   
   1. **Verify** you are correctly charged L$10  
   2. **Verify** that the image is uploaded and appears in the inventory  
   3. **Verify** that the image can be opened and displays the size as "1024px x 1024px"


###  **3.5 Communication** {#3.5-communication}

####  **3.5.1 Nearby Chat** {#3.5.1-nearby-chat}

1. User A & B: Chat with each other using the chat button at the bottom of the screen and nearby chat.  
   * **Verify** that the chat displays correctly in the Conversations floater and that it can also be seen in local chat to the left of the screen.  
2. User A & B: Copy this string \- mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
3. Paste it into nearby chat and click send  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  
4. Resize Conversation floater.  
   * **Verify :** text field and text entry field resizes appropriately as you resize the floater.  
5. Click on “Move conversation to a separate window “\>” button.  
   * **Verify :** selected conversation moved to a separate window.  
6. Click on “Bring it back” in messages pane to restore conversation.  
   * **Verify :** conversation returned.  
7. Hover mouse over any resident in Messages Pane and click on “i” icon.  
   * **Verify** : the mini inspector looks the same as any other resident mini inspector and contains the following correct information:  
     1. Resident name  
        2. Title  
        3. Profile picture  
        4. Age  
        5. Biography  
        6. “View full profile” button.

####  **3.5.2 IM Chat** {#3.5.2-im-chat}

1. User A: Right-click on User B: and select "IM" from the Menu.  
2. User A: In the new IM window send a message to User B:  
   * User A & B: **Verify** chat is showing correctly in the IM window and that it is Docked above the user's chicklet on the right side of the screen  
3. User B: Reply to the Newly Received IM from User A:  
   * User A & B: **Verify** you both were able to exchange IM's and that all correct indicators for IM received were shown/heard.  
4. User A : share prim to user B.  
   * **Verify** :user B received an offer.  
5. User B : accept offer.  
   * Verify : prim moved to Inventory without crashing.  
6. User A & B: Copy this string \- mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
7. Paste it into chat and click send  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  
8. User A & B: If you are friends, click on the People Side Tray tab, click each others name and select remove, then select yes to the following dialog.  
9. User A & B: Open your Inventory \> Calling Cards and remove any cards for each other if present.  
10. User A: Right-click on User B: Select "Add Friend"  
11. User B: Accept User A's Offer of Friendship.  
12. User A & B: Open the People tab \> Friends List as well as Inventory \> Calling Cards  
    * User A & B: **Verify** the other user appears online in both locations.  
13. Resize Conversation floater.    
    * **Verify :** text field and text entry field resizes appropriately as you resize the floater.  
14. Click on “Move conversation to a separate window “\>” button.  
    * **Verify :** selected conversation moved to a separate window.  
15. Click on “Bring it back” in messages pane to restore conversation.  
    * **Verify :** conversation returned.  
16. Hover mouse over any resident in Messages Pane and click on “i” icon.  
    * **Verify** : the mini inspector looks the same as any other resident mini inspector and contains the following correct information:  
      1. Resident name  
         2. Title  
            3. Profile picture  
            4. Age  
            5. Biography  
            6. “View full profile” button.

####  **3.5.3 Group Chat** {#3.5.3-group-chat}

1. User A: Click the Communicate Drop-down Menu from the top main toolbar and select Groups.  
   * User A: **Verify** that the Groups window appears  
2. User A: Click on the \+ and New Group... then name your group. Check the preferences for "Show in search" and "Anyone Can Join" then click Create Group.  
   * User A: **Verify** that you see a dialog to verify the group will contain Moderate content, and click No.  
   * User A: **Verify** that you see a dialog to verify you wish to spend L$100 to create the group, and click Yes.  
3. User A: Right click on User B and invite to group  
   * User B: **Verify** you get the invitation to the group and accept.  
4. User A & B: Open a chat window with the group  
5. User A & B: Chat with each other  
   * User A & B: **Verify** chat is showing correctly in the IM window and that it is Docked above the groups chicklet on the right side of the screen  
6. User A & B: Copy this string \- mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
7. Paste it into chat and click send  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  
8. Resize Conversation floater.    
   * **Verify :** text field and text entry field resizes appropriately as you resize the floater.  
9. Click on “Move conversation to a separate window “\>” button.  
   * **Verify :** selected conversation moved to a separate window.  
10. Click on “Bring it back” in messages pane to restore conversation.  
    * **Verify :** conversation returned.  
11. Hover mouse over any resident in the Conversation Pane.  
    * Open mini-inspector.  
      1. **Verify** : the mini inspector looks the same as any other resident mini inspector and contains the following correct information:  
         1. Resident name  
         2. Title  
         3. Profile picture  
         4. Age  
         5. Biography  
         6. “View full profile” button.

         

#### **3.5.4 Ad-hoc chat** {#3.5.4-ad-hoc-chat}

1. Open Friends Tab in People panel (Ctrl+Shift+G).  
2. Select 2+ users and press Enter button.  
* **Verify :** ad-hoc conversation started.  
* **Verify :** chat is showing correctly in the Conversation floater.  
3. User A : Copy this string \- mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
4. Paste it into chat and press Enter to send message.  
* User A & B: **Verify** the text displays correctly, and the google link displays on a new line  
5. Resize Conversation floater.    
* **Verify :** text field and text entry field resizes appropriately as you resize the floater.  
6. Click on “Move conversation to a separate window “\>” button.  
* **Verify :** selected conversation moved to a separate window.  
7. Click on “Bring it back” in messages pane to restore conversation.  
* **Verify :** conversation returned.  
8. Hover mouse over any resident in Messages Pane.  
* Open mini-inspector.  
  * **Verify** : the mini inspector looks the same as any other resident mini inspector and contains the following correct information:  
    1. Resident name  
    2. Title  
    3. Profile picture  
    4. Age  
    5. Biography  
    6. “View full profile” button.  
9. Hover mouse over any resident in Conversation Pane.  
   * Open mini-inspector.  
   * **Verify** : the mini inspector looks the same as any other resident mini inspector and contains the following correct information:  
     1. Resident name  
     2. Title  
     3. Profile picture  
     4. Age  
     5. Biography  
     6. “View full profile” button.

   


####  **3.5.5 Local Voice** {#3.5.5-local-voice}

1. User A: click on the Speak button and start talking  
   * User B: **Verify** you able to hear and respond to User A  
   * **Verify** : you see the speak indicator moving over avatar’s head and in Conversation floater \-\> Nearby chat.  
   * Verify : speak button in Conversation Pane is active.

####  **3.5.6 Group Voice** {#3.5.6-group-voice}

1. Start Group chat , click on “Open voice connection” button in Message Pane in Conversation floater and then press “Speak” button.  
   * **Verify** that you are connected to the group call and can speak and be heard, and hear others.  
   * **Verify** : you see the speak indicator moving in Conversation floater \-\> Group chat.  
   * **Verify** : that the “Open voice connection” button has changed to “Close voice connection”.

####  **3.5.7 IM Voice** {#3.5.7-im-voice}

1. User A: Right click on a User B and select IM, then click on “Open voice connection” (telephone icon) button in Messages Pane.  
   * User B: **Verify** you get a message asking if you would like to accept a call from User A.  
2. User B: Click on “Answer” and begin the voice call.  
   * **Verify** Users A & B  are able to talk and hear each other.  
   * **Verify** : you see the speak indicator moving in Conversation floater \-\> IM   
3. User B: Click on “Ignore”.  
   * User A **Verify:** you see notification message: “Your call has ended. You will now be reconnected to Nearby Voice Chat”.  
   * User B **Verify:** you see the same notification message.  
4. Repeat step 1  
   * User B: Verify you get a message asking if you would like to accept a call from User A.  
5. User B: Click on “Open IM instead”.  
   * User A, **Verify:** you get a message at the top-right corner “\*Username\* has declined your call. You will now be reconnected to Nearby Voice Chat”  
   * User B, Verify: a new instant message floater has opened for user A.

#### **3.5.8 Ad-hoc voice** {#3.5.8-ad-hoc-voice}

1. Open Friends Tab in People panel (Ctrl+Shift+G).  
2. Select 2+ users and press Enter button.  
3. Click on “Open voice connection” button.  
   * **Verify** that you are connected to the group call and can speak and be heard, and hear others.  
   * **Verify** : you see the speak indicator moving in Conversation floater \-\> Group chat.  
   * **Verify** : that the “Open voice connection” button has changed to “Close voice connection”.



#### **3.5.11 Gestures and Sounds** {#3.5.11-gestures-and-sounds}

1. FIRST \- Detach all Animation Override objects from your avatar  
2. User A: Go to the Communicate top drop down and choose  Gestures- ensure that the gesture uses animation and sound  
   * User A & B: **Verify** that you both see the animation play and hear any accompanying sounds

#### **3.5.12 Collapse/Expand elements in Conversation floater** {#3.5.12-collapse/expand-elements-in-conversation-floater}

1. Toggle *Communicate \> Conversation* menu item to On  
2. Click on “Collapse/Expand this list” button.  
   * **Verify:** List is collapsed.  
3. Click on “Collapse/Expand this list” button.  
   * **Verify:** List is expanded.  
4. Click on “Collapse this pane” button.  
   * **Verify:** messages pane collapsed.  
5. Click on any conversation in conversation pane.  
* **Verify:** messages pane expanded.



