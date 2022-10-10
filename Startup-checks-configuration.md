**Mac@IBM Enrollment Helper** includes multiple startup checks:
- App Version check. Logic that leverages the **Jfrog Artifactory API**;
- Device Management State check. To prevent to start the enrollment workflow on devices already under management.

## App Version Check
In this use case the app is hosted on Jfrog Artifactory. 
On the Artifactory entry we can define properties for the artifact. We're going to define a `min_allowed_build_nr` that will represent the base on which make the comparison with the running app build number.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Version%20check/artifactory.png">

At the startup (Welcome page) the app immediately checks whether the current build number is higher or equal than the minimum allowed version defined in the Artifactory. The possible outcomes of this check are:
1. Current build number higher than the minimum allowed one -> the user can continue with the enrollment.
2. Current build number lower than the minimum allowed one -> the user is prompted with a warning alert that will redirect them to the download page where they can find the latest version as defined in the custom configuration settings.
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Version%20check/option-2.png">
3. Impossible to make comparison due to network errors or other unforseen issue -> the user is prompted with a warning alert that will provide two options:
   1. A "Download latest" button that will redirect them to the download page
   2. A "Continue" button that will allow them to continue with the enrollment process
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Version%20check/option-3.png">

**Note:** We're working to make this logic more flexible and generic in order to support different ways to check if the app version is up to date.

## Device Management State Check
**Mac@IBM Enrollment Helper** check at startup if the device on which it is running already have a Management Profile installed.
The possible behaviours are 3:
- The device is not managed;
- The device is managed by your company;
- The device is managed by an unknown organization.

In order to let **Mac@IBM Enrollment Helper** be able to differentiate the behaviour between your organization management and an unknown organization management you need to define in the `Environment.swift` file the correct values for:
```
static let testDefaultManagementProfileName: String = "Company Management Profile"
static let qaDefaultManagementProfileName: String = "Company Management Profile"
static let prodDefaultManagementProfileName: String = "Company Management Profile"
```

If the app detect an existing management on the device an alert will appear. You can customize the text message for the alert by changin the default values for it in `Localizable.strings` file.
```
"management_check_alert_message_enrolled_generic" = "This computer is already registered with <COMPANY NAME>. If you are experiencing issues with the <COMPANY NAME> App Store, contact IT Support for assistance.";
"management_check_alert_message_enrolled_company" = "An existing Management Profile from another organization has been found. It must be removed before proceeding. If you are having issues, contact IT support for assistance.";
```

All this startup checks can be disabled by simply setting false to these variables:
```
static let testAreStartupChecksEnabled: Bool = false
static let qaAreStartupChecksEnabled: Bool = false
static let prodAreStartupChecksEnabled: Bool = false
```
in the `Environment.swift` file.