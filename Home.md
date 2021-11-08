**Mac@IBM Enrollment Helper** is a native macOS application that assists with the **Jamf Pro OTA enrollment experience**.
It provides an UI that will follow and guide the user through the OTA device enrollment in Jamf Pro.

The app consists in a simple paged UI with 5 elements/pages:

### Welcome
A classic welcome page. Show the company name and a logo/image.
NB: in case the "app version check" is enabled it is done on this page.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Home/page-1.png">

### Rosetta 2 Installation for Apple Silicon devices
This page appears (if Rosetta 2 installation is enabled in the app configuration) only on Apple Silicon devices and of course only if Rosetta 2 isn't installed yet.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Home/page-2.png">
<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Home/page-2.1.png">

### Connection to JPS to download the profile
A simple webview that redirects the user to the JPS instance to login and start the enrollment. The download of the profile from Jamf Pro is automatically detected and handled in background.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Home/page-3.png">

### Profile installation helper
Once the profile has been downloaded the app triggers the installation and helps the user to reach the correct page on System Preferences to complete the installation.
In background the app start checking the computer invitation status with the Jamf Pro API in order to detect when the user successfully installed the profile.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Home/page-4.png">

### Waiting for Jamf binary 
The app detected the profile installation and now presents a waiting page to let the user understand that a process is ongoing in background. When the Jamf binary is ready, before to trigger any prompt to the user, it should first kill the enrollment helper process.
In background the app has anyway a 20 min (customisable in the configuration) timer at the end of which if it found the Jamf binary on the user device the app will start the selfservice and close itself.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Home/page-5.png">


## Where to start?
To learn how to configure these UIs you need to complete some steps:
1. Set the correct values in the code. Follow the instructions on the [Configuration](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Configuration) wiki page.
2. Understand how to handle secrets and how to configure it on the device that will build the app. Follow the instructions on the [Handle secrets](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Handle-secrets) wiki page.
3. Rebrand the app. Follow the instructions on the [Rebranding the application](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Rebranding-the-application) wiki page.
4. Archive, sign and notarize the app. Follow the instructions on the [Archive, sign and notarize](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Archive,-sign-and-notarize-the-app) wiki page.