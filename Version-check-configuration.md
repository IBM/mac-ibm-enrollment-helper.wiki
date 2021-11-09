**Mac@IBM Enrollment Helper** includes an app version check logic that leverages the **Jfrog Artifactory API**.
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