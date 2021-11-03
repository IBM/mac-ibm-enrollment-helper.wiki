**Mac@IBM Enrollment Helper** needs some little configuration info previous to work properly for you.

Open the Xcode project and reach the `Environment.swift` file located in the `Mac@IBM Enrollment Helper` main folder.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Configuration/environment-file-location.png">

As you can see from the structure of this file it provides three different objects:
* `Environment` object that provides the correct values to the app based on the environment we're using;
* `Constant` object where we store all constant values.
* `Configuration` object where we can define all the customisable values the app should use based on the environment.

The app is enabled to work on an **environment based** set of configurations so you'll be free to define different values for the configurable items based on the environment you want to use the app.

The app by default make use of the `prod` (Production) environment. To change it you should set a different one for the `environment` preference key for the app, ex. `defaults write com.you.app.bundle.id environment ENV_KEY`.
The available **environment** are:
* Test -> `test` environment key
* QA -> `qa` environment key
* Production -> `prod` environment key

The only thing you need to do here is to replace the values of the variables inside the `Configuration` object with the correct one for your use.

**Rosetta 2 Installation**

Boolean value that define if to check Rosetta 2 installation on M1 device and so
to show the related installation page.
```
static let testIgnoreRosettaInstallation: Bool = false
static let qaIgnoreRosettaInstallation: Bool = false
static let prodIgnoreRosettaInstallation: Bool = false
```

**Artifactory configuration for app version check** (learn more [here](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Version-check-configuration))

Boolean value that define if to run the app version check on the welcome page or not.
If false you can avoid to set the other 'Artifcatory configuration' parameters.
```
static let testIsAppVersionCheckEnabled: Bool = false
static let qaIsAppVersionCheckEnabled: Bool = false
static let prodIsAppVersionCheckEnabled: Bool = false
```
The remote installer file name for version checking (ex. Enrollment Helper.dmg)
```
static let testRemoteFileName: String = ""
static let qaRemoteFileName: String = ""
static let prodRemoteFileName: String = ""
```
Artifactory folder urls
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

**Jamf configuration for profile download and installation check**

The Jamf Pro Server base urls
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
Selfservice app custom path
```
static let testAppStorePath: String = "/Applications/Some App Store.app"
static let qaAppStorePath: String = "/Applications/Some App Store.app"
static let prodAppStorePath: String = "/Applications/Some App Store.app"
```
Selfservice app standard url scheme (constant by default, no really need to configure this item)
```
static let testAppStoreURL: String = "selfservice://"
static let qaAppStoreURL: String = "selfservice://"
static let prodAppStoreURL: String = "selfservice://"
```

**Default timeouts**

Timeout in seconds for the "profile installation" check.
This timeout runs in background on the "Open system preference" page and when expired trigger an alert that ask the user to install the profile in System Preferences, then it reset itself and restart in background.
```
static let testDefaultCheckProfileTimeInterval: TimeInterval = 300
static let qaDefaultCheckProfileTimeInterval: TimeInterval = 300
static let prodDefaultCheckProfileTimeInterval: TimeInterval = 300
```
Timeout in seconds for the "enrollment started" check.
This timeout runs in background on the last page of the process and when expired make the app to check if the Jamf binary is available on the user device, if so it runs the selfservice app and close the Enrollment Helper.
```
static let testDefaultCheckEnrollmentStartedTimeInterval: TimeInterval = 1200
static let qaDefaultCheckEnrollmentStartedTimeInterval: TimeInterval = 1200
static let prodDefaultCheckEnrollmentStartedTimeInterval: TimeInterval = 1200
```

For the next step you should check the [Handle secrets](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Handle-secrets) wiki page.