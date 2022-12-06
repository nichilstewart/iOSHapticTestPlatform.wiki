## Overview
TestFlight is the testing distribution service offered within Apple's App Store Connect development platform. We use TestFlight to distribute our app to various testers to find bugs and contribute haptic data to HaRVI Lab's research projects.

## TestFlight Setup
TestFlight is configured after uploading a mobile app to Apple's App Store Connect platform. We have currently setup TestFlight for the mobile app and can handle all distributions through the HaRVI Lab's Apple account. Access can be found [here](https://appstoreconnect.apple.com/).

## Creating Test Groups
Creating or modifying a test group can be done within the App Store Connect platform. After locating the '2048 Haptic Game' app on the HaRVI Lab Apple App Store Connect account, locate 'Internal Testing' from the lefthand display bar. 

To add a group, click the '+' symbol next to 'Internal Testing'. To modify an existing group, select that group below 'Internal Testing'. New members and invites are handled within the group display. Members must accept their TestFlight invites in order to be able to start testing through the App Store's TestFlight application.

## Testing
To perform testing, download the 'TestFlight' application on the iOS Apple App Store. Within the app, enter the invite send by the testing group invitation link. You should be able to download the 2048 app onto your iPhone through the TestFlight app and begin testing immediately!

## Crash Reports
All crash reports found within the TestFlight page in Apple's App Store Connect. Clicking on 'Crashes' under the 'Feedback' tab displays a variety of recent app crashes with their dates, builds, device models, and device iOS version. Many of these reports can be clicked on and redirected to Xcode, which displays the full crash report as well as the last line of code executed before the crash. This is very useful for debugging and can be used to find and resolve application crashes.