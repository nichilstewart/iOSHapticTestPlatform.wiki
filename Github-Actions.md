## Overview
Github Actions is a CI/CD platform directly integrated into the `iOSHapticTestPlatform` repository. Github Actions provides testing reports for our preconfigured test cases and lets us know which tests our current build is passing and failing.

## Github Actions Setup
Our Github Actions configuration folder is located at `iOSHapticTestPlatform/tree/main/.github/workflows`. There are 2 different configuration files both for the mobile app located at `iOSHapticTestPlatform/tree/main/mobileapp` and for the server located at `iOSHapticTestPlatform/tree/main/server`. The mobile tests include everything located within the `twofortyeightTests` and `twofortyeightUITests` folders within the mobile app. 

## Add Testcases
Test cases can be added within the `iOSHapticTestPlatform/tree/main/mobileapp` and `iOSHapticTestPlatform/tree/main/server` folders themselves and will be automatically added to the tests considered by Github Actions.

## Check build status
Checking Github Actions test results can be done by selecting 'Actions' from the Github project overview bar next to 'Pull Requests' and 'Projects'