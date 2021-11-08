**Mac@IBM Enrollment Helper** provide an app version check logic that leverage **Jfrog Artifactory API**.
In this use case the app is hosted on the Jfrog Artifactory. 
On the artifactory entry we can define properties for the artifact. We're going to define a `min_allowed_build_nr` that will represent the base on which make the comparison with the running app build number.

<img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Version%20check/artifactory.png">

At the startup (Welcome page) the app immediately check if the current build number is higher or equal than the minimum allowed one defined in the artifactory. The possible outcome of this check are:
1. Current build number higher than the minimum allowed one -> the user can continue with the enrollment.
2. Current build number higher than the minimum allowed one -> the user is prompted with a warning alert that will redirect he/she to the download page where to find the latest version.
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Version%20check/option-2.png">
3. Impossible to make comparison due to network errors -> the user is prompted with a warning alert that will provide 2 options:
   1. A "Download latest" button that will redirect he/she to the download page
   2. A "Continue" button that will allow he/she to continue with the enrollment process
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Version%20check/option-3.png">

We're working to make this logic more flexible and generic in order to support different way to check if the app version is up to date.