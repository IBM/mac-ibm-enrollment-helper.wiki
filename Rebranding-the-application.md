### Changing the application name and bundle identifier
<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Rebranding/rebranding-1.png">    

1. To change the application name open the project in Xcode. In Project Navigator select "Mac@IBM Enrollment Helper" and double-click on the target name "Mac@IBM Enrollment Helper" as indicated by the number 1 on picture above.  
2. To change the bundle identifier at number 2 - see detailed description [here](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Archive,-sign-and-notarize-the-app#the-steps)

### Changing default texts
1. To change the default verbiage for the various pages open file `Localizable.strings` located in `Mac@IBM Enrollment Helper -> Resources`.
2. Here are defined all the text strings used in the app. Customize it as you wish though pay attention to substituting the following placeholders: `<APP NAME>`, `<COMPANY NAME>`, `<MANAGEMENT PROFILE NAME>`, `<HELP>`.
3. Press `CMD+S` to save the changes.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Rebranding/rebranding-2.png">

### Changing application icons
To change the App Icon, use Project Navigator to reach the folder `Resources -> Assets.xcassets`. Simply drag the new icon files with the correct spec on top of the existing ones in Xcode and it will automatically replace it.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Rebranding/rebranding-3.png">

The icon files must follow this spec:
* **Supported file**: JPEG, PNG
* **Icon sizes**:
  * 16x16pt 
  * 16x16@2x -> 32x32pt
  * 32x32pt
  * 32x32pt@2x -> 64x64pt
  * 128x128pt
  * 128x128pt@2x -> 256x256pt
  * 256x256pt
  * 256x256pt@2x -> 512x512pt
  * 512x512pt
  * 512x512pt@2x -> 1024x1024pt

Continue on to the  [Archive, sign and notarize](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Archive,-sign-and-notarize-the-app) wiki page for the next step.