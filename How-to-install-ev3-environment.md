1. Install Visual Studio Code
2. Click extensions (usually the bottommost panel to the left)
3. Install Python and ev3dev-browser plugins
4. Clone this repo
5. Open it (I think Open Workspace does the trick)
6. Connect EV3 through USB
7. Go to the file panel (topmost)
8. You see EV3DEV DEVICE BROWSER section that may be collapsed at the bottom
9. Open it and click the link within (something like "search for device")
10. The editor will prompt you to select which device to connect to. There should be one option. Click it.
11. You should now see your ev3dev kit in the device browser, with a circle that is initially yellow but soon turns green
12. After that you can see the files on your kit in the device browser as well
13. by hovering over the device browser subsection header a download icon appears, click on that to move whole project to the kit
14. You can rightclick files in the device browser to run them on the kit
15. by rightclicking the kit you can also have SSH connection

## To connect with Bluetooth
1. Make the EV3 blutooth discoverable from the onscreen menu
2. Search for it in your computers bluetooth browser and try to connect
3. Accept the connection on ev3 screen
4. Now EV3 knows about your machine, you may need to connect to it using EV3 on screen menu. You can also use the on-screen menu to reconnect later.
5. Connection attempt probably gives you errors: Don't panic!
6. The status should be reading: "Configuring" or "Connecting". Just wait and it will turn to "Connected".
7. The EV3 ip address is shown at the top row of it's screen