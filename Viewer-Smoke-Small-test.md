## Setup
The tests require 3 test accounts are available, and that 2 accounts are members of the same group - preferably a small group they can spam.

## 3 Functional Testing

###  3.1 Logging In

####  3.1.1 First Time Login

1. Run the viewer with the following command line argument:  “--set FirstLoginThisInstall True”.  (for Mac: open viewername.app --args --set FirstLoginThisInstall True)
2. You can enter a username into the username field.  
3. You can enter a password into the password field and the characters are replaced by dots.  
4. When the username **or** password fields are empty, the Log In button is disabled.  
5. When the username field and the password fields are not empty, the Log In button is enabled.  
6. Resizing the login window causes the content to realign itself properly. If the login window is very small you may not see all the content \- the images won’t scale for example \- but that is acceptable.  
7. Entering a valid username and invalid password then pressing the Log In button starts the login process then returns to the same screen with an error message.  
9. Entering a valid username and valid password then pressing the Log In button logs you in.
10. Verify the Avatar Welcome Pack floater is open.

#### 3.1.3 Regular Login-My favorite places Log In

1. Start the viewer normally (without any special command line parameter)
2. The login screen default state is now set to show a login location field with a dropdown arrow. 
3. The initial state after starting the viewer displays the label “My last location”.  
4. Opening the menu reveals options for “My home” and any favorites you have set (you have to have logged in once to get these).  
5. Selecting “My home” and logging in, takes you to your home region and location when you log in.  

#### 3.1.4 Regular Login-Type a location Log In and My last location

1. Start the viewer normally.
2. The initial state after starting the viewer displays filled username and password fields.  
3. With this default selected, the Login button is enabled  
4. Entering a region name/location and logging in, takes you to that region and location \- eg. Morris/50/50 (if that region allows you to teleport anywhere \- not always the case)
5. Restart the viewer.
6. The initial state of the location field will show the region name/location from the last session
7. Selecting “My last location” and logging in, takes you to the location from the last session.

#### 3.1.6 Login Page Web Content

1. Login web page loads.  
2. It contains information about upcoming events, blogs, destinations, hot locations, grid status.  


---


####  3.4.5 My Inventory

1. Click the My Inventory icon on the toolbar  (looks like a suitcase)  
   1. **Verify** that the Inventory window is opened  
   2. **Verify** that the four tabs My Inventory, Recent, Worn, and Favorites are visible and when selected display the correct page  
2. Click the ' \+ ' icon on the top of the panel  
3. Select upload image and follow directions to upload this "1793x896 becomes 2048x512.png" image. <br><img src="https://github.com/user-attachments/assets/534faa10-204a-4344-8b58-0933f741eebc" alt="1793x896 becomes 2048x512" width="400" height="200"/>
   1. **Verify** you are correctly charged L$10 (or less if the account is premium)
   2. **Verify** that the image is uploaded and appears in the inventory  
   3. **Verify** that the image can be opened and displays the size as "2048px x 512px"

####  3.4.6 Object rez and take

1. Right-click the terrain and choose Build from the context menu.
2. **Verify** the Build floater appears.
3. Left-click on the terrain.
4. **Verify** a box is created on the terrain. (This assumes you are in a location where you are allowed to rez objects)
5. Open the Inventory window with ctrl-i.
6. Right-click the box and choose Take in the context menu.
7. **Verify** the box disappeared from the world.
8. **Verify** the box appeared in the Inventory world in the Objects folder and is called Object.
9. Drag the Object from the Objects folder onto the terrain.
10. **Verify** the box appears on the terrain.
11. (Clean up) Right-click the box on the terrain and choose Delete in the context menu.

### 3.5 Communication

####  3.5.1 Nearby Chat

1. User A & B: Chat with each other using the chat button at the bottom of the screen and nearby chat.  
   * **Verify** that the chat displays correctly in the Conversations floater and that it can also be seen in local chat to the left of the screen.  
2. User A & B: Copy this string \- 👻🙂 mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
3. Paste it into nearby chat and click send  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  


####  3.5.2 IM Chat

1. User A: Right-click on User B: and select "IM" from the Menu.  
2. User A: In the new IM window send a message to User B:  
   * User A & B: **Verify** chat is showing correctly in the IM window.  
3. User B: Reply to the Newly Received IM from User A:  
   * User A & B: **Verify** you both were able to exchange IM's and that all correct indicators for IM received were shown/heard.  
4. User A : share prim to user B.  
   * **Verify** :user B received an offer.  
5. User B : accept offer.  
   * **Verify** : prim moved to Inventory.  
6. User A & B: Copy this string \- 👻🙂 mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
7. Paste it into IM chat and click send  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  


####  3.5.3 Group Chat

1. User A & B: Open a chat window with a group  
2. User A & B: Chat with each other  
   * User A & B: **Verify** chat is showing correctly in the IM window  
6. User A & B: Copy this string \- 👻🙂 mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
4. Paste it into chat and click send  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  


#### 3.5.4 Ad-hoc chat

1. Open Friends Tab in People panel (Ctrl+Shift+F).  
2. Select 2+ users and press Enter button.  
   * **Verify :** ad-hoc conversation started.  
   * **Verify :** chat is showing correctly in the Conversation floater.  
3. User A : Copy this string \- 👻🙂 mélange visait à recréer entraîné façon 本項では主にオペラ作品について扱う "españolito" través alóctona Vårfrukyrkan i Skänninge är en lógico e a emoção à dedução został osadzony w więzieniu rozpoczęła praktykę lekarską Ausmaß der Rotfärbung geschützter На лаціне размаўляла На лаціне размаўляла.¶[http://www.google.com/](http://www.google.com/)  
4. Paste it into ad hoc chat and press Enter to send message.  
   * User A & B: **Verify** the text displays correctly, and the google link displays on a new line  


## 3.6 Movement and Camera
### 3.6.1 Flying
#### 3.6.1.1. Click the Walk/run/fly button on the bottom toolbar and select the Fly icon 
   * **Verify** you immediately begin flying
#### 3.6.1.2. Move around the landscape using the keyboard arrows
   * **Verify** that your selections match the movement displayed on screen
#### 3.6.1.3. Move around the landscape using the Movement Control directional pad on screen
   * **Verify** that your selections match the movement displayed on screen

### 3.6.2 Walking
#### 3.6.2.1. Click the Walking mode button on the walk/run/fly floater
#### 3.6.2.2. Move around the landscape using the keyboard arrows
   * **Verify** that your selections match the movement displayed on screen
#### 3.6.2.3. Move around the landscape using the directional pad on screen
   * **Verify** that your selections match the movement displayed on screen


### 3.6.3 Running
#### 3.6.3.1. Click the Running mode button on the walk/run/fly floater. 
#### 3.6.3.2. Move around the landscape using the keyboard arrows
   * **Verify** that your selections match the movement displayed on screen and are the same as Walk but with a running animation and faster
#### 3.6.3.3. Move around the landscape using the directional pad on screen
   * **Verify** that your selections match the movement displayed on screen and are the same as Walk but with a running animation and faster

### 3.6.4 Camera controls
1. Click the Camera Controls button and select in turn each of the preset camera modes
   * For each, **verify** that the camera moves to the expected location, and can be reset to the default position
2. Move the camera view around the landscape using the Alt-arrows and Alt-Ctrl-arrows key combinations
   * **Verify** that your selections match the camera movement displayed on screen
3. Move the camera using the directional pad on screen
   * **Verify** that your selections match the camera movement displayed on screen


## 3.8 Region Crossing & Teleports
### 3.8.1 Attachments and Region Boundaries
1. Attach some attachments, party hats, popguns, anything else you can find to test with.
2. Fly across several sim boundaries with your attachments on. Zig zag a lot
   * **Verify** that your attachments are there when you cross a border

### 3.8.2 Attachments and Teleporting
1. Teleport from your location in your current Sim to another location in the same Sim
   * **Verify** you appear in the same Sim, and depending on P2P settings (on the Selected spot, The Parcels Landing Point, The Sims Centre, the nearest available parcel with P2P Enabled or if the sim is still using a Hub that you have arrived there).
   * If teleport is not allowed in the Sim, **verify** that a notification is received.
2. Teleport 5 times to other Sims (Enter a name in the navigation bar's location field or Double Click on the Map Itself)
   * **Verify** you appear in the expected Sim, and depending on P2P settings (on the Selected spot, The Parcels Landing Point, the sim's centre, the nearest available parcel with point-to-point Enabled or if the sim is still using a Hub that you have arrived there)
   * **Verify** that your attachments are still attached on arrival, and that you can walk/fly after you arrive.
