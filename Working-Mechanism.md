> NOTE: A live demonstration of project has been recorded and added to the documentation. Please [Visit this page](https://github.com/jyshnkr/PicToSend_G03_iOS_Project/wiki/Project-Demonstration) to get a better idea.

<p align="center">
<h1 align="center"><b> Step-By-Step Walkthrough of the application </b></h1>
</p>

<p align="center">
1. When user launches application, the app greets the user with launch screen Logo
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/main/Design_Prototypes/assets/PTS%20LOGO.png" width="321px"  height="694.5px">
</p>

<p align="center">
2. The app navigates the user to the home screen. All the functionalities of this app are located on the top navigation bar
    <ul align="center"> A. Connection Handler [Top Leftmost NavBar button] </ul>
    <ul align="center"> B. Connections Info [Second to the Top Leftmost NavBar button] </ul>
    <ul align="center"> C. Direct Message [Second to the Top RightMost NavBar button] </ul>
    <ul align="center"> D. Image Picker [Top RightMost NavBar button] </ul>
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/2daf8bfc89685577676a6fb20caf4236b0f54d55/Design_Prototypes/assets/PTS%20HomeScreen.png" width="321px"  height="694.5px">
</p>

<p align="left-justified">
3. Firstly, the user has to initiate connection with other device to start sharing the media. For this, the user has to click on the connection handler button. An alert will be shown asking user to select an action i.e., Host a session or Join a session
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/2daf8bfc89685577676a6fb20caf4236b0f54d55/Design_Prototypes/assets/PTS%20connection%20prompt.png" width="321px"  height="694.5px">
</p>

<p align="left-justified">
4. When the user clicks on Host a session, a session will be initiated behind the scenes. In this stage, the device will start broadcasting itself using existing wifi or bluetooth connection. If none of them exists, the device itself create a new connection and broadcasts/advertises itself.
</p>

<p align="left-justified">
5. On the other hand, the other user needs to connect with aforementioned broadcasting device to send/receive media. For this, the other user has to select 'Join Session' in the connection prompt upon clicking the connection handler button.
</p>

<p align="left-justified">
6. A new screen appears on the phone listing all the broadcasting devices. The user can connect up to 7 devices and can send/receive media from all connected devices simultaneously. 
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/2daf8bfc89685577676a6fb20caf4236b0f54d55/Design_Prototypes/assets/PTS%20mCbrowser.png" width="321px"  height="694.5px" width="321px"  height="694.5px">
</p>

<p align="center">
7. After selecting a specific device, a new connection prompt will be sent to hosted device whether to accept/decline the connection.
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/bb0e7f800d57da2661974fd4ff0a556f943331fe/Design_Prototypes/assets/PTS%20connection%20request.png" width="321px"  height="694.5px">
</p>

<p align="left-justified">
8. Depending upon the user action on the hosted device (Accept/decline), status will be shown on the mcBrowser window (Connection Handler Screen). Here, the user accepted the connection with iPhone 12 Pro Max. Now, either of the users can send/receive media.
</p>

<p align="left-justified">
9. Now the connected device/hosted device can share media with other device. For this, either of the users must click on the Image picker button. A new screen with a gallery of images will be shown. The user has to pick an image and click on use photo.
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/78098f9f71ebaaec4fc4d8c790d39d8c8e5a49c3/Design_Prototypes/assets/Screen%20Shot%202022-02-01%20at%2010.03.27%20AM.png" width="1440px"  height="900px">
</p>

<p align="left-justified">
10. As soon as the action completed, the selected image will appear on sent device home screen as a grid icon and will be delivered  immediately to all the connections at the same time. The received image will be shown on other connection's Home Screen.
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/78098f9f71ebaaec4fc4d8c790d39d8c8e5a49c3/Design_Prototypes/assets/PTS%20image%20received.png" width="321px"  height="694.5px">
</p>

<p align="left-justified">
11. The user has been provided with an additional functionality to know the devices he/she has connected to. For this, the user needs to click on 'i' button (Connections Info button) to get the list of all connected devices.
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/78098f9f71ebaaec4fc4d8c790d39d8c8e5a49c3/Design_Prototypes/assets/PTS%20connected%20device.png" width="321px"  height="694.5px">
</p>

<p align="left-justified">
12. On top of all, a bonus feature has been added to the application which is 'Direct message'. If a user wants to send a greeting or a message, he/she has to click on message icon. An alert with an editable text area is shown. The user has to click on editable area, type a message and click on Send. As soon as the user clicks on send, the message will be delivered immediately with the connection device.
</p>

<p align="center">
  <img class="center" src="https://github.com/jyshnkr/PicToSend_G03_iOS_Project/blob/main/Design_Prototypes/assets/PTS%20Message%20sent%20and%20received.png" width="1440px"  height="900px">
</p>


