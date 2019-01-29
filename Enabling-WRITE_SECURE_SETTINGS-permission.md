### Setting up adb
To use adb with your device, you’ll need to enable developer options and USB debugging:

* Open Settings, and select "About".
* Tap on "Build number" seven times.
* Go back, and select "Developer options". Depending on the version of android this may be under the general settings options of your phone, or under system.
* Scroll down, and check the "Android debugging" entry under "Debugging".
* Plug your device into your computer.
* On the computer, open up a terminal/command prompt and type adb devices.
* A dialog should show on your device, asking you to allow usb debugging, choose "OK" (and optionally if you are on your computer you may check "always allow").

**You must have developer options and USB debugging enabled on the device for this to work.**
## Using ADB

Download the official package for your OS from the [Android Developer Web site](https://developer.android.com/studio/releases/platform-tools.html).

Extract the downloaded zip package.

Follow the steps for your OS:

- [Linux/MacOS](#linuxmacos)
- [Windows](#windows)

***

### Linux/MacOS

Open a terminal session and follow 3 steps:

**Check if the device is connected**

_If adb is not in your PATH, you should cd to the extracted folder._

Enter this command in a terminal session:

```
adb devices
```

_This is how the output should look like:_

![](https://user-images.githubusercontent.com/5472275/51564209-8659e500-1e86-11e9-935b-d6f2a7a190e0.png)



**Grant WRITE_SECURE_SETTINGS permission**  

Enter this command in a terminal session:

```
adb shell pm grant uk.co.richyhbm.monochromatic android.permission.WRITE_SECURE_SETTINGS
```

_This is how the output should look like:_

![](https://user-images.githubusercontent.com/5472275/51564208-85c14e80-1e86-11e9-8c8d-03b35465eba6.png)


**Check for granted permissions**  

Enter this command in a terminal session:

```
adb shell dumpsys package uk.co.richyhbm.monochromatic
```

If you see **android.permission.WRITE_SECURE_SETTINGS: granted=true** in the install permissions list, you are done.

![](https://user-images.githubusercontent.com/5472275/51564207-85c14e80-1e86-11e9-9fd5-8d53e95729ad.png)

***

### Windows

**Check if the device is connected**

Enter the folder of the extracted package and open a PowerShell (or Command Prompt) window here. You can use SHIFT+right click. Or you can search the internet if you like to read more about it.

![](https://user-images.githubusercontent.com/5472275/51564210-8659e500-1e86-11e9-952d-331bd8f18ac5.png)

Enter the following command and hit ENTER:

```
.\adb.exe devices
```

![](https://user-images.githubusercontent.com/5472275/51564212-8659e500-1e86-11e9-9426-a7b111288eaf.png)

**Grant WRITE_SECURE_SETTINGS permission**  

Enter the following command and hit ENTER:

```
.\adb.exe shell pm grant uk.co.richyhbm.monochromatic android.permission.WRITE_SECURE_SETTINGS
```

![](https://user-images.githubusercontent.com/5472275/51564213-8659e500-1e86-11e9-8c60-27afc845559e.png)


**Check for granted permissions**  

Enter the following command and hit ENTER:

```
.\adb.exe shell dumpsys package uk.co.richyhbm.monochromatic
```

If you see **android.permission.WRITE_SECURE_SETTINGS: granted=true** in the install permissions list, you are done.

![](https://user-images.githubusercontent.com/5472275/51564211-8659e500-1e86-11e9-83ac-9bd86c09dbfd.png)


___

**Official SDK Platform Tools**  is available for Windows, Mac and Linux [here](https://developer.android.com/studio/releases/platform-tools.html)

**WRITE_SECURE_SETTINGS** permission documentation is available [here](https://developer.android.com/reference/android/Manifest.permission.html#WRITE_SECURE_SETTINGS)

**Android Device Bridge (adb)** documentation is available [here](https://developer.android.com/studio/command-line/adb.html)

**Based on the [Tiles Support Instructions](https://github.com/TilesOrganization/support/wiki/How-to-use-ADB-to-grant-permissions)**