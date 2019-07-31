## Basic Usage
1) Open Eclipse
2) Open the project you will run eye tracking on
3) Configure socket port if required
4) Connect to Core
5) Start Tracking using the iTrace Core
6) Stop Tracking using the iTrace Core
7) Disconnect from the Core
    * **Always disconnect before closing Eclipse to ensure all XML tags in the output data are properly closed**

## Before You Begin
To get eye tracking data, this plugin uses the iTrace-Core. You must have this program installed before you can use the extension. It is available here: https://github.com/iTrace-Dev/iTrace-Core

Ensure the iTrace Eclipse Plugin has been installed as described here, [[Installing the iTrace Eclipse Plugin]]

## Viewing the iTrace Eclipse Plugin Window
You should see an iTrace window pane with controls if you have used it before. If it is your first time using the tool, click "Open Perspective" icon and select "iTrace" from the list of available perspectives.

## Changing the Socket Port
The socket port number setting can be found by going to Window > Preferences and from that menu clicking on iTrace. You can change the socket port number to your desired value and click Apply. 

This change goes into effect when you click the 'Connect to Core' button so do this before beginning a session. Ensure all socket port changes are also done to the iTrace Core Application. Mismatched socket ports will result in you being unable to connect the two tools.

## Connecting to iTrace Core
The iTrace Eclipse plugin window contains a button labeled 'Connect to Core'. Clicking it will prompt the plugin to attempt to connect to the socket port specified in your iTrace Settings. Once successfully connected the button text will change to say 'Disconnect'.

iTrace Core must be running to successfully connect to it and must be using the the same socket port that iTrace Eclipse Plugin is using. 

## Recording Data
Start and stop data collection using the iTrace Core application. You can continue to record new sessions without reconnecting the plugin by choosing Start Tracking again after you Stop Tracking as long as you have not disconnected the plugin yet. Starting a new session causes the plugin to end the current session, close the session output file, and create a new session and output file.

## Disconnect from iTrace Core 
If you are completely finished with data collection from your subject, stop the tracker using the iTrace Core application and then click 'Disconnect' on the plugin. Closing Eclipse without disconnecting will leave you with invalid XML. 