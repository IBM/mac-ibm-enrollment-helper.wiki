Since this app leverage **Jamf Pro API**, it needs to handle JPS credentials to authenticate this API calls.

### How we hide secrets?

There are many ways to handle secrets in a macOS apps built in Xcode, the best way is to not have any secret in your code of course but in this case we must handle it in some way so we've chosen the best available option for us: obfuscating the secret using build time code generation and **GYB**.
**GYB** is a lightweight templating system that allows you to use Python code for variable substitution and flow control.
You can find it on the [Swift Github repo](https://github.com/apple/swift/blob/main/utils/gyb.py) (To ease this task for you we'vre already included it in our repo).

**Generating (and not committing)** Swift files from GYB while pulling secrets from environment variables solves the problem of leaking credentials in source code. Of course this still fails to guard against common static analysis tools so we decided to add a combination of Swift and Python code (via GYB) to obfuscate secrets in a way that’s more difficult to reverse-engineer.

As you can see from the file `Secrets.swift.gyb` file located in `Mac@IBM Enrollment Helper/Model/Gyb` folder our solution implements an `xor` cipher using a salt that’s generated randomly each time.
Secrets are pulled from the environment, encoded by a **Python** function and stored in a build time generated file `Secrets.swift` as `[UInt8]` array literals together with the equivalent swift function to decode it at runtime. 
The `Secrets.swift` file will not be committed to the git (it has been added to the `.gitignore`).

### Where Xcode pulls these secrets from?

The `Secrets.swift.gyb` template automatically pulls from the environment:
* TEST_JSS_AUTH
* QA_JSS_AUTH
* PROD_JSS_AUTH
* ARTIFACTORY_API_KEY

And encode the values in the `Secret.swift` file. 
These environment variables must be available when you build your app in Xcode. Below you'll find a couple of examples of correct build pipeline.

1. If you run the Xcode build/archive in **Jenkins** using **Fastlane** you need to define this 4 (3 if you don't use artifactory for app version check) parameters in that job. 
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Handle Secrets/jenkins.png">
2. If you run the Xcode build/archive on you Mac the better way to pass these secrets is storing it in your **Keychain**. We already support this solution.
   <img src="https://github.com/IBM/mac-ibm-enrollment-helper/blob/main/Images/Handle Secrets/keychain.png">
   In Xcode -> `Mac@IBM Enrollment Helper` target -> `Build Phases` -> First `Run Script` phase. This script first check if that variables are available in the environment and if not pulls it from the Keychain searching for:
   * EH_TEST_JSS_AUTH
   * EH_QA_JSS_AUTH
   * EH_PROD_JSS_AUTH
   * EH_ARTIFACTORY_API_KEY

For the next step you should check the [Rebranding the application](https://github.com/IBM/mac-ibm-enrollment-helper/wiki/Rebranding-the-application) wiki page.