### Changing the application name and bundle identifier
<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Rebranding/rebranding-1.png">    

1. To change application name open the project in Xcode, in Project Navigator select "Mac@IBM Enrollment Helper" and double click on the target name "Mac@IBM Enrollment Helper" (nr. 1 on picture above).  
2. Then change bundle identifier (nr. 2 on picture above) - see detailed description [here](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Archive,-sign-and-notarize-the-app#the-steps)

### Changing default texts
1. To change a default texts you see on every page open file `Localizable.strings` located in `Mac@IBM Enrollment Helper -> Resources`
2. As you can see here are defined all the text strings used in the app. Customize it as you wish paying attention in substituting at least the placeholders: `<APP NAME>`, `<COMPANY NAME>`, `<MANAGEMENT PROFILE NAME>`, `<HELP>`.
3. Press `CMD+s` to save the changes

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Rebranding/rebranding-2.png">

### Changing application icons
To change the App Icon, in Project Navigator select and right click folder `Resources -> Assets.xcassets`. Simply drag the new icons file with the correct spec on top of the old ones in Xcode and it will automatically replace it.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Rebranding/rebranding-3.png">

The icon files must have this spec:
* **Supported file**: JPEG, PNG.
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

For the next step you should check the [Archive, sign and notarize](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Archive,-sign-and-notarize-the-app) wiki page.