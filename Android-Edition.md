## Testing Tools

* NativeDriver - http://code.google.com/p/nativedriver/
* JUnit - http://www.junit.org/
* Android Emulator - Download - http://developer.android.com/sdk/index.html
* Intellij IDE - Suggested - http://www.jetbrains.com/idea/download/ _The free Community Edition should meet your needs_

## General Setup information

1.   Using the command line, setup a new project folder
1.   Download and install NativeDriver, JUnit and the GIT project into the folder.


## Download and Install the Android Project for GitHub

* _[Commandline]:_ git clone git@github.com:jorgej/RapidFTR---Android.git

## Download and Installing NativeDriver

http://code.google.com/p/nativedriver/wiki/GettingStartedAndroid

## Starting the Android Tests

Prepare the Android device to receive NativeDriver requests

1. Enable port forwarding to bind the device port to a port on your PC. This allows the NativeDriver client to communicate with the device through a normal TCP connection.

 * _[Commandline]:_  adb forward tcp:54129 tcp:54129

2. This restarts the app with instrumentation enabled. The NativeDriver ServerInstrumentation class listens for requests to drive the app on a device port in a JSON Wire Protocol, which is almost identical to that protocol used by Selenium WebDriver.

 * _[Commandline]:_  adb shell am instrument com.rapidftr/com.google.android.testing.nativedriver.server.ServerInstrumentation

## Notes

* There is currently a problem with trying to automate any Android version less than 2.2.





