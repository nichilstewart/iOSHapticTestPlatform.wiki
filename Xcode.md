## Overview
The mobile application for the 2048 game is written in Swift for iOS devices, a language and platform developed by Apple. We have chosen to develop the application using Apple's Xcode editor for better integration with the App Store Connect service and easier visibility of crash reports.

## Project Setup
Xcode must be downloaded before setting up the project. The project can be setup in Xcode's welcome menu by opening `twofortyeight.xcodeproj` located in `iOSHapticTestPlatform/mobileapp`. 

## Project Layout
The mobile app is broken into 3 main sections: the app itself (`mobileapp/twofortyeight`), general test cases (`mobileapp/twofortyeightTests`), and UI test cases (`mobileapp/twofortyeightUITests`). 

The app contains folders 'Game' for all game UI elements, engine functionality, state information, and storage functionality. All project configurations, such as bundle ID, organization, and testing paths can be located by selecting the 'twofortyeight' app logo at the root of the project manager.

## Local Builds
The project can be built locally by selecting the 'play' button as per the details below. Either an iOS device or an emulator must be selected to build the project. The application will be built and then loaded onto the selected device.

## Crash Reports
All crash reports found within the TestFlight page in Apple's App Store Connect. Clicking on 'Crashes' under the 'Feedback' tab displays a variety of recent app crashes with their dates, builds, device models, and device iOS version. Many of these reports can be clicked on and redirected to Xcode, which displays the full crash report as well as the last line of code executed before the crash. This is very useful for debugging and can be used to find and resolve application crashes.

## Uploading to App Store Connect
The 'twofortyeight' project can be directly uploaded from Xcode to Apple's App Store Connect via internal tooling. First, build the most recent version of the application via 'Product -> Run'. After building and running the project, archive the project via 'Product -> Archive'. Afterwards, the Archives page listing all recent archives of the application should pop up. Select the version to upload to App Store Connect and first select 'Validate App' to make sure it can be uploaded. Next, select 'Distribute App' to upload the application to the HaRVI Lab's App Store Connect account. 

In order to connect the project to the HaRVI Lab's App Store Connect account, first configure the bundle identifier in the project to `edu.usc.harvilab.2048`. Next, make sure the Team has been configured within the Xcode preferences. You should be able to test the connection and authenticate using a signed certificate from the account. 