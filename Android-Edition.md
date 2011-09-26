## Testing Tools

* NativeDriver - http://code.google.com/p/nativedriver/
* JUnit - http://www.junit.org/
* Android Emulator - Download - http://developer.android.com/sdk/index.html

## Download and Installing NativeDriver

http://code.google.com/p/nativedriver/wiki/GettingStartedAndroid

## Starting the Android Tests

adb forward tcp:54129 tcp:54129

adb shell am instrument com.rapidftr/com.google.android.testing.nativedriver.server.ServerInstrumentation