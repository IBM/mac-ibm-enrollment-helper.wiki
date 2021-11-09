Since this app leverages the **Jamf Classic API**, it needs credentials to authenticate the API calls.

### How do we hide secrets?

There are many ways to handle secrets within a macOS app built in Xcode. Obviously, the best way is to not include any secrets in your code at all. So instead of prompting for authentication when the app tries to call the API, we've chosen to obfuscate the secret using build time code generation and **GYB**.
**GYB** is a lightweight templating system that allows you to use Python code for variable substitution and flow control which can found on the [Swift Github repo](https://github.com/apple/swift/blob/main/utils/gyb.py). For ease of access we've also included it in our repo here.

**Generating (and not committing)** Swift files from GYB while pulling secrets from environment variables solves the problem of leaking credentials in source code. Of course this still fails to guard against common static analysis tools so we decided to add a combination of Swift and Python code (via GYB) to obfuscate secrets in a way that’s more difficult to reverse-engineer.

As you can see from the `Secrets.swift.gyb` file located in the `Mac@IBM Enrollment Helper/Model/Gyb` folder our solution implements an `xor` cipher using a salt that’s generated randomly each time.
Secrets are pulled from the environment, encoded by a **Python** function and stored in a build time generated file `Secrets.swift` as `[UInt8]` array literals together with the equivalent Swift function to decode it at runtime. 
The `Secrets.swift` file will not be committed to the git as it has been added to the `.gitignore`.

### Create the API account in Jamf Pro
In order to monitor the enrollment status an account in Jamf Pro with API access will need to be created. The steps below will outline how to make that account and then add that information into the defined secrets section.

* Log in to the JPS console with an account that has admin privileges. Navigate to **Settings** > **System Settings** > **Jamf Pro User Accounts and Groups**.
* Click on `New` and choose `Create Standard Account`.
* Fill in the account name and password information (other fields can be filled in as desired) then select the `Priviledges` tab.
* Select `Jamf Pro Server Objects` and assign the `Read` priviledge to `Computer Enrollment Invitations`.
* Save the created account.

After creating the account, you must then create a base64 encoded string that contains the account name and password separated by a colon. There are multiple ways to do this but in the example below we will simply echo a string in Terminal and pipe the output to the base64 binary:

`echo "MY_JPS_ACCOUNT:MY_PASSWORD" | base64`

Once you have entered this command the resultant base64 encoded string will form the application password or environment variable that is fed into the secrets workflow.

### Where does Xcode pull these secrets from?

The `Secrets.swift.gyb` template automatically pulls from the environment:
* JPS credentials. This is the base64 encoded string created previously
  * TEST_JSS_AUTH 
  * QA_JSS_AUTH
  * PROD_JSS_AUTH
* Articactory credentials. This is a [Jfrog access token](https://www.jfrog.com/confluence/display/JFROG/Access+Tokens).
  * ARTIFACTORY_API_KEY

Then encodes the values into the `Secret.swift` file. 
These environment variables must be defined and available when you build your app in Xcode. Below you'll find a couple of examples of the correct build pipeline.

1. If you run the Xcode build/archive in **Jenkins** using **Fastlane** you need to define these four (three if you don't use Artifactory for the app version check) parameters in that job. 
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Handle Secrets/jenkins.png">
2. If you run the Xcode build/archive on you Mac, you can store these variables as `application password` items in your **Keychain**.
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Handle Secrets/keychain.png">
   In Xcode -> `Mac@IBM Enrollment Helper` target -> `Build Phases` -> First `Run Script` phase. This script first checks whether those variables are available in the environment and if not pulls them from the Keychain by searching for:
   * EH_TEST_JSS_AUTH
   * EH_QA_JSS_AUTH
   * EH_PROD_JSS_AUTH
   * EH_ARTIFACTORY_API_KEY

Continue on to the [Rebranding the application](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Rebranding-the-application) wiki page for the next step.