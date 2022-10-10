**Mac@IBM Enrollment Helper** requires a few configuration changes to work in your environment.

Open the Xcode project and select the `Environment.swift` file located in the `Mac@IBM Enrollment Helper` main folder.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Configuration/environment-file-location.png">

As you can see from the structure of this file it provides three different objects:
* `Environment` object that provides the correct values to the app based on the environment we're using;
* `Constant` object where we store all constant values.
* `Configuration` object where we can define all the customizable values the app should use based on the environment.

The app is enabled to work on an **environment based** set of configurations so you'll need to define different values for the configurable items based on your Jamf Pro setup.

The app by default makes use of the `prod` (Production) environment. To change it you should set a different one for the `environment` preference key for the app, ex. `defaults write com.you.app.bundle.id environment ENV_KEY`.
The available **environments** are:
* Test -> `test` environment key
* QA -> `qa` environment key
* Production -> `prod` environment key

The only thing you need to do here is to replace the values of the variables inside the `Configuration` object with the correct one for your use. For example, if you only have one Jamf Pro environment (or do not care about configuring the app for a test/QA environment) then the environment should be left to the default setting.

**Rosetta 2 Installation**

Boolean value that define if to check Rosetta 2 installation on M1 device and so to show the related installation page.
```
static let testIgnoreRosettaInstallation: Bool = false
static let qaIgnoreRosettaInstallation: Bool = false
static let prodIgnoreRosettaInstallation: Bool = false
```

**Artifactory and Device Management configuration for app startup checks** (learn more [here](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Startup-checks-configuration))

Boolean value that defines whether to run the app startup checks on the welcome page or not.
If false you can ignore the other 'Artifcatory configuration' parameters.
```
static let testAreStartupChecksEnabled: Bool = false
static let qaAreStartupChecksEnabled: Bool = false
static let prodAreStartupChecksEnabled: Bool = false
```
The remote installer file name for version checking (ex. Enrollment Helper.dmg)
```
static let testRemoteFileName: String = ""
static let qaRemoteFileName: String = ""
static let prodRemoteFileName: String = ""
```
Artifactory folder URLs
```
static let testArtifactoryURLString: String = "https://artifactory.folder.url"
static let qaArtifactoryURLString: String = "https://artifactory.folder.url"
static let prodArtifactoryURLString: String = "https://artifactory.folder.url"
```
Where to redirect the user if the app version check fails.
```
static let testVersionCheckFailedRedirectURLString: String = "https://url.where.to.redirect.user"
static let qaVersionCheckFailedRedirectURLString: String = "https://url.where.to.redirect.user"
static let prodVersionCheckFailedRedirectURLString: String = "https://url.where.to.redirect.user"
```
The default name of the Management Profile for your company
```
static let testDefaultManagementProfileName: String = "Company Management Profile"
static let qaDefaultManagementProfileName: String = "Company Management Profile"
static let prodDefaultManagementProfileName: String = "Company Management Profile"
```

**Jamf configuration for profile download and installation check**

The Jamf Pro Server base URLs
```
static let testEnvURLString: String = "https://jss.url"
static let qaEnvURLString: String = "https://jss.url"
static let prodEnvURLString: String = "https://jss.url"
```
Default enrollment profile file name
```
static let testDefaultProfileFileName: String = "enrollmentProfile.mobileconfig"
static let qaDefaultProfileFileName: String = "enrollmentProfile.mobileconfig"
static let prodDefaultProfileFileName: String = "enrollmentProfile.mobileconfig"
```
Self Service app custom path
```
static let testAppStorePath: String = "/Applications/Some App Store.app"
static let qaAppStorePath: String = "/Applications/Some App Store.app"
static let prodAppStorePath: String = "/Applications/Some App Store.app"
```
Self Service app standard URL scheme (constant by default, no really need to configure this item)
```
static let testAppStoreURL: String = "jamfselfservice://"
static let qaAppStoreURL: String = "jamfselfservice://"
static let prodAppStoreURL: String = "jamfselfservice://"
```

**Default timeouts**

Timeout in seconds for the "Profile Installation" check.
This timeout runs in background on the "Open System Preference" page and when expired will trigger an alert that asks the user to install the profile in System Preferences. 
It will then reset itself and restart in background.
```
static let testDefaultCheckProfileTimeInterval: TimeInterval = 300
static let qaDefaultCheckProfileTimeInterval: TimeInterval = 300
static let prodDefaultCheckProfileTimeInterval: TimeInterval = 300
```
Timeout in seconds for the "Enrollment Started" check.
This timeout runs in background on the last page of the process and when expired the app will check to see if the Jamf binary is available on the user device. If so it launches the Self Service app and closes the Enrollment Helper.
```
static let testDefaultCheckEnrollmentStartedTimeInterval: TimeInterval = 1200
static let qaDefaultCheckEnrollmentStartedTimeInterval: TimeInterval = 1200
static let prodDefaultCheckEnrollmentStartedTimeInterval: TimeInterval = 1200
```

Continue on to the [Handle secrets](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Handle-secrets) wiki page for the next step.