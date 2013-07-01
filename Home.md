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

Then, in Eclipse do "File->Import->Android->Existing Android Code Into Workspace", and point to the directory where you cloned the repo.

#### Building and running the project

Use the normal Eclipse "Clean and build" process.  Then, run the Android project on your device or an Android emulator.  Yup, its that easy!

### Customization

#### Setting up your own Google Maps v1 API key

To see map tiles when using the Google Maps v1 API, you'll need to get your own Maps API key.  You can replace the current key with your own key in the [`gps_map.xml`](https://github.com/barbeau/gpstest/blob/master/res/layout/gps_map.xml#L31) layout file.