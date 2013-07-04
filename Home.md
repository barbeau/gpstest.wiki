#GPSTest

<img src="https://dl.dropboxusercontent.com/u/46443835/GPSTest/GPSTestDevice1.png" width="287" height="498" align=right />

GPSTest is the most popular [open-source](http://www.apache.org/licenses/LICENSE-2.0.html) GPS testing application for [Android](http://www.android.com/).  Its intended primarily for platform and application developers so they can better understand how GPS is implemented and used in an Android application, but can also be useful to end users curious about GPS!

Download the app via the [Google Play store](https://play.google.com/store/apps/details?id=com.android.gpstest).

[![Google Play logo](http://www.android.com/images/brand/android_app_on_play_logo_large.png)](https://play.google.com/store/apps/details?id=com.android.gpstest)

See the [Release Notes](https://github.com/barbeau/gpstest/wiki/Release-Notes) for version details.

### Developer Guide

First, you'll need a JDK installed.  I recommend [JDK 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

Next, I suggest you use [Eclipse](http://www.eclipse.org/downloads/) for an IDE (The "EE" version is suggested).  You'll also need the [Android SDK](http://developer.android.com/sdk/index.html) and [Android Plugin for Eclipse](http://developer.android.com/sdk/installing/installing-adt.html).

#### Getting the code

The GPSTest is versioned using Git, so you can use your favorite Git client or the [Eclipse Git Plugin "EGit"](http://www.eclipse.org/egit/download/) to clone the repository

Here's the Github repo:

`https://github.com/barbeau/gpstest.git`

If you plan on submitting improvements, I suggest you fork this project (instead of cloning this repo directly) and work off of your forked repo so you can commit to your own GPSTest repository and use Github's Pull Request feature to submit improvements for review.

Then, in Eclipse do `File->Import->Android->Existing Android Code Into Workspace`, and point to the directory where you cloned the repo.

Since ActionBarSherlock (ABS) is used to support the Action Bar on older Android devices, you'll also need to import the ABS project included in the repo - so, again do `File->Import->Android->Existing Android Code Into Workspace` and point to the `ActionBarSherlock` folder within the main project.

And, the Google Play Services SDK is used for the Google Maps API v2, you'll also need to import this project include in the repo - so, do `File->Import->Android->Existing Android Code Into Workspace` again and this time point to `google-play-services_lib` folder within the main project.

#### Building and running the project

At this point its a good idea to clean all the projects.  Then, build the ActionBarSherlock project.  Then, build the Google Play Services SDK project.  Finally, build GPSTest.

Then, run the Android project on your device or an Android emulator.  

**NOTE** - To run GPSTest when using the Google Play services SDK and Google Maps API v2, you must use either:

* A compatible Android device that runs Android 2.2 or higher and includes Google Play Store.
* The Android emulator with an [AVD that runs the Google APIs platform based on Android 4.2.2 or higher](http://stackoverflow.com/questions/13691943/this-app-wont-run-unless-you-update-google-play-services-via-bazaar/13869332#13869332).

### Customization

#### Setting up your own Google Maps v2 API key

To see map tiles when using the Google Maps v2 API under debug mode, you'll need to get your own Maps v2 API key via the [Google API console](https://code.google.com/apis/console/) and configure it for your debug key - see [these instructions](https://developers.google.com/maps/documentation/android/start#the_google_maps_api_key).  You can replace the current key with your own key in the [`AndroidManifest.xml`](https://github.com/barbeau/gpstest/blob/master/AndroidManifest.xml#L68) file.

### Troubleshooting

If the projects won't compile, check the `Properties->Android` tab for the GPSTest project, and make sure the two library projects (ActionBarSherlock and Google Play Services) are included as library references.  If they aren't, remove whatever projects are listed there and re-add these two projects.  Then, clean all the projects and rebuild them as stated above.

Please feel free to ask questions on the GPSTest Google Group:
https://groups.google.com/forum/#!forum/gpstest_android