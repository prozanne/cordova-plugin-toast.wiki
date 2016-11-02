{!toc}


# Prerequisites

Following are the steps to install and run apps in TV:

 - Connect your PC and TV to the same network. (same network means same router)
 - Set “Developer Mode” in the TV.
 - Download SDK and and connect to TV with SDK.
 - **Latest firmware (version number should be more than 1400.0)**

# Registering Certificate
You should register device profile and author signature before running application on TV.

 - [How to register certificate](/develop/getting-started/building-your-first-app/how-to-register-certificate/)

# How to set "Developer Mode" in the TV
1. After starting the TV, press “Smart Hub” button. You will see a screen like following:
![][1]

2. Enter the "Apps” panel.
![][2]

3. After entering “Apps” panel, enter the “Magic” sequence (buttons numbered with "1", "2", "3", "4" and "5" in sequence).
It will show an interface for setting "Developer Mode".

![][3]

4. Set "Developer Mode" to "On", and then enter the IP address of your personal computer which will be connected to TV.
![][4]

5. After completing all setting, reboot the TV.
![][5]

6. You can see a screen like below, when you re-enter "Apps panel" after rebooting.
"**Developer Mode**" will be marked on the top of the screen.
![][6]


**If you want to disable "Developer Mode", please proceed as follows** :

Please select "Off" in "Developer mode" setting on window screen.
![][7]

If the "Developer mode" value is set to "Off", it is in disabed state.
![][8]


# Remote Device Manager

1. Run "Remote Device Manager"(  ![][9]) at "Connection Explorer" of SDK IDE.
![][10]

2. Click “New” button to add the extra IP address of the TV you will connect to.
![][11]

3. Add the IP address of the TV which will be connected.
![][12]

4. Select the IP address you want to connect to among several IP addresses and connect to it. <font color = red>(If you want to connect device, you should set "Developer mode" ON. )</font>
![][13]

5. After all of the above steps, you can see the connection on the “Connection Explorer”.
![][14]

6. Right click on target device and click "**Permit to install application**"

# How to run/debug App using SDK IDE
- Run mode :  “ Run As”
![][15]

- Debug mode (Remote Web Inspector) : “ Debug As”
![][16]

# Troubleshoot

While installing the app on TV, developer can face several issues. Some of the commonly occurring errors are  :

 - Error 1009, 1010, 1013
   - Each error number meanings are :
     -  <font color = red>1009 : App uninstall fail</font>
     The meaning of this message is a state that can not uninstall the app using command because of internal device problems.
     Please uninstall your app manually from the "Apps" panel of the device.
     -  <font color = red>1010 : App install fail</font>
      The reason of App installation failure are diverse.
      Typical problem is a certificate problem.
      Please check your certificate and try again.
     -  <font color = red>1013 : App run fail</font>
       The meaning of this message is a state that can not run the app using command due to internal device problems.
       Please run app again, or reboot device.


 - "You are not an authorized user!" error and "Null Pointer" error (NPE)
    - The error message that occurred in the older version of the device firmware and SDK.
    Please update device firmware and SDK. 


 - Failed to get device profile version
       ex) ProfileInfo.java(257) - Failed to get a device information from '100.101.102.103:26101'ProfileInfo.java(257) - Failed to get a device information from '100.101.102.103:26101'
    - The message occurs only in 2015 device.
   This error message has no effect on the app running.
   Please ignore this message.


 - How the app is uninstalled when launching an app?
       When we launch an app on TV, previous version is overwritten or uninstalled?
    - The previous version app will uninstall automatically when you install the app.


 - Steps to install apps or widgets from USB? Which TV model supports it?
    - The app installation feature from USB is not supported anymore due to security reasons.


 - Why some apps run perfectly on Web Simulator but fail to run on Tizen TV or Emulator?
    - The web engine of Web Simulator is different with the TV and Emulator.
   Therefore, the behavior of Web Simulator with TV and emulator may vary.
    Please final check in emulator and TV.


 - Port 26101 issue. How to open it? How developer can access it
    - The 26101 port are internal to the device.
   The user should not open it separately.


 - Possible reasons behind freezing/hanging of IDE on MacBook. Troubleshooting mechanism
    - Please update your JDK of MacOS.



  [1]: /media/1088/1-2.png
  [2]: /media/1089/2-1.png
  [3]: /media/1090/3.png
  [4]: /media/1091/4.png
  [5]: /media/1092/5.png
  [6]: /media/1093/6.png
  [7]: /media/1094/001.png
  [8]: /media/1095/0012.png
  [9]: /media/1096/remote.png
  [10]: /media/1097/7-1.png
  [11]: /media/1098/8.png
  [12]: /media/1099/9.png
  [13]: /media/1100/10.png
  [14]: /media/1101/11.png
  [15]: /media/1102/run.png
  [16]: /media/1103/debug.png