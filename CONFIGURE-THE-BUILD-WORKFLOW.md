## Now we’re ready to configure Bitrise to build the project and run the same tests that we’ve set up for the app.

> ❗️  ⚠️  ❗️  we’ll creating two app instances, one for each platform. This is to separate the code integration and eventually for the release deployment of changes made to the app.
Due to how young React Native is as a platform, there will be times when there are unexpected bugs that only occurs only on Android or iOS.

# Step 01
- first, rename the one you just created to reactNativeAppCICD-iOS. You can do that by going to the `Settings tab` and updating the `Title field`. We need to do this so we won’t get confused, because Bitrise uses the name of the GitHub repo by default.
Once that’s done, go through the same steps that you just followed to create a new app. Don’t forget to rename the new instance to reactNativeAppCICD-android.

# Step 02
- SETTING UP `DETOX` (iOS only) [App with Detox tests](https://github.com/marocraft/detoxAppTest).
> Detox doesn't support yet `android` configuration for RN >= 54 🚧 
- SETTING UP `JEST`, by default react native install jest with packages, so take a look on the [__tests__](https://github.com/marocraft/reactNativeCICD/tree/master/__tests__) folder to custome your own snapshot test.

❗️  So Since we don’t want Jest to be matching our newly created Detox tests, limit it to only look for tests inside the `__tests__` directory:
``` Javascript
// package.json
"jest": {
  // current config here...
  "testMatch": ["<rootDir>/__tests__/*"]
},
```
# Step 03
- make sure that ou managed to run the app locally. Because if it wouldn’t work locally then it’s not going to work on the CI server either.
- Run `Jest` tests
```bash
   npm test -u
```
- Run `detox` tests
```bash
    detox test -c ios.sim.debug --reuse
    detox test -c android.emu.debug --reuse (hope that detox can support the new RN ASAP 🙏 )
```
# Step 04
## CONFIGURE BUILD WORKFLOW FOR iOS
> make sure that The `Stack` section is the type of machine where each of your workflows will be executed. In this case, we’re selecting `Xcode 9.4` because it’s the latest stable version that’s currently available for iOS development. 

- 1 Activate SSH key (RSA private key) 
- 2 Git Clone Repository
- 3 Install dependencies
```bash
    npm install
```
- 4 Install Detox dependencies
```bash
    #!/usr/bin/env bash
    # fail if any commands fails
    set -e
    # debug log
    set -x
    echo "Installing Detox dependencies..."
    npm install -g detox-cli
    brew tap wix/brew
    brew install applesimutils --HEAD
```
- 5 Jest Snapshot test
```bash
    #!/usr/bin/env bash
    # fail if any commands fails
    set -e
    # debug log
    set -x

    # write your script here
    echo "Running snapshot tests..."
    yarn test
```
- 6 Build iOS app with Detox
```bash
    #!/usr/bin/env bash
    set -e
    set -x

    echo "Building iOS app..."
    detox build -c ios.sim.debug
```
- 7 Test iOS app with Detox
```bash
    #!/usr/bin/env bash
    set -e
    set -x

    echo "Testing iOS app..."
    detox test -c ios.sim.debug
```
## CONFIGURE BUILD WORKFLOW FOR ANDROID
>click on the `Workflow` tab and click on the `Stack` tab. This time, select `Android & Docker, on Ubuntu 16.04 - LTS Stack` as the default stack. for best environment for building an Android app with React Native

- 1 Activate SSH key (RSA private key) 
- 2 Git Clone Repository
- 3 Install dependencies
```bash
    npm install
```
- 4 Build Debug APK
```bash
    #!/usr/bin/env bash
    set -e
    set -x

    echo "Building debug APK"

    cd android
    ./gradlew assembleDebug
```
# Step 05
- RUN THE BUILD ON BITRISE 🎉 🎊 

# Conclusion
That’s it! In this tutorial, you learned how to use Bitrise for a solid mobile continuous integration setup. Specifically, you learned how to set up a custom build workflow that runs Jest snapshot tests, Detox end-to-end test, and then build the app. ✋ 
