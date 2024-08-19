This page describes the techniques used to understand the BLE [Communication Protocol](communication-protocol), if you want to learn how to do it yourself.

# Requirements
- Android device
    - tested on Google Pixel 5a running Android 14
- Computer running Windows, Linux, or Mac OS
    - tested on Windows 10
- [Wireshark](https://www.wireshark.org/download.html)
    - Online capture requires you to enable the optional component `Androiddump` during Wireshark installation. Otherwise, you will only be able to analyze Bluetooth dumps captured by the Android OS offline, which is more annoying.
- [Anova](https://anovaculinary.com) Precision Cooker sous vide
- [Anova Android app](https://play.google.com/store/apps/details?id=com.anovaculinary.android) ([old versions](https://apkpure.com/anova-culinary/com.anovaculinary.android/versions) because [Bluetooth control will be removed in September 2025](https://support.anovaculinary.com/hc/en-us/articles/27322197681165-The-Original-Anova-Precision-Cooker-Bluetooth-Bluetooth-WIFI-remote-connectivity-sunsetting))
    - tested with 3.4.11

# Capture
1. Enable Developer Mode on your Android device.
    1. Go to Settings › About phone and tap on **Build number** 8 times.
    1. Go to Settings › System › Developer options › Debugging and enable **USB debugging**.
1. Connect your Android device to your computer with a USB cable.
1. Install Android Command Line Tools, available with the [standalone Android SDK Platform Tools](https://developer.android.com/studio#command-line-tools-only) or [Android Studio](https://developer.android.com/studio).
1. Run `adb devices` to make sure ADB can connect to your device. If prompted, accept the permissions prompt on your phone to allow debugging from your computer.

## Online capture
1. Start Wireshark.
1. On the Welcome to Wireshark screen, double click the `Android Bluetooth Btsnoop Net` interface.
    - If this interface doesn't appear, make sure `Androiddump` was installed with Wireshark, your Android device is connected to your computer, Developer Mode and USB Debugging are both on, and your computer is authorized to debug your Android device, then restart Wireshark.
1. Perform any actions you want to intercept on your Android device, such as using the Anova app to change the desired temperature or start cooking.

## Offline capture
1. Enable Bluetooth dumps on your Android device.
    1. Go to Settings › System › Developer options and set **Enable Bluetooth HCI snoop log** to **Enabled**.
    1. Reenable Bluetooth on your Android device.
1. Perform any actions you want to intercept on your Android device, such as using the Anova app to change the desired temperature or start cooking.
1. Transfer the Bluetooth dump to your computer by running the following command on your computer.
    ```sh
    adb bugreport dump
    ```
1. Extract `FS/data/misc/bluetooth/logs/btsnoop_hci.log` from `dump.zip`.
1. Open `btsnoop_hci.log` in Wireshark.

# Analysis
1. You can use the following display filter to only show relevant requests and responses.
    ```text
    btatt.opcode == 0x52 || btatt.opcode == 0x1b
    ```
1. You can color requests and responses differently so you can visually identify the message flow.
    1. Find a packet where the Bluetooth Attribute Protocol's Opcode is `Write Command (0x25)`, right click on the Opcode in the packet details panel, choose **Colorize with Filter**, and pick a color for requests.
    1. Repeat the previous step for the `Handle Value Notification (0x1b)` Opcode, choosing a different color for responses.
1. You can show the payload text in the packet list's Info column so you can visually scan the message contents.
    1. In the Bluetooth Attribute Protocol in the packet details panel, right click Value, and choose **Decode As…**
    1. Change the BT ATT Handle field's Current value from `(none)` to **`Data`** (all the way at the bottom of the gigantic dropdown menu), then click OK.
    1. Right-click the Data section in the packet details panel, then enable Protocol Preferences › **Show data as text**.