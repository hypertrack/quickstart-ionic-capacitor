# Ionic Capacitor Quickstart for HyperTrack SDK

[![GitHub](https://img.shields.io/github/license/hypertrack/quickstart-ionic-capacitor?color=orange)](./LICENSE)
[![hypertrack-sdk-ionic-capacitor](https://img.shields.io/badge/hypertrack_sdk_ionic_capacitor-4.4.0-brightgreen.svg)](https://github.com/hypertrack/sdk-ionic-capacitor)

[HyperTrack](https://www.hypertrack.com/) lets you add live location tracking to your mobile app. Live location is made available along with ongoing activity, tracking controls and tracking outage with reasons. 

This repo contains an example Ionic Capacitor app that has everything you need to get started.

For information about how to get started with Ionic Capacitor SDK, please check this [Guide](https://www.hypertrack.com/docs/install-sdk-ionic-capacitor).

## How to get started?

### Create HyperTrack Account

[Sign up](https://dashboard.hypertrack.com/signup) for HyperTrack and get your publishable key from the [Setup page](https://dashboard.hypertrack.com/setup).

### Set up the environment

Install Node.js 22 and npm. For Android, use JDK 21. The commands below run the Ionic CLI through npm.

[Environment setup](https://capacitorjs.com/docs/getting-started/environment-setup)
[Getting started with Ionic Capacitor](https://capacitorjs.com/docs/getting-started/with-ionic)

### Clone the quickstart and install dependencies

```sh
git clone https://github.com/hypertrack/quickstart-ionic-capacitor.git
cd quickstart-ionic-capacitor
npm ci
```

For iOS, [install CocoaPods](https://guides.cocoapods.org/using/getting-started.html#installation) to integrate the plugin and its bundled iOS SDK.

### Update the publishable key

Replace `Paste_your_publishable_key_here` in [AndroidManifest.xml](android/app/src/main/AndroidManifest.xml) and [Info.plist](ios/App/App/Info.plist) with your HyperTrack publishable key.

### [Set up silent push notifications](https://hypertrack.com/docs/install-sdk-ionic-capacitor/#set-up-silent-push-notifications)

HyperTrack SDK needs Firebase Cloud Messaging to manage on-device tracking as well as enable using HyperTrack cloud APIs from your server to control the tracking.

### Run the app

For Android, run `npm exec --yes --package=@ionic/cli@7.2.1 -- ionic capacitor run android`.

For iOS, run `npm exec --yes --package=@ionic/cli@7.2.1 -- ionic capacitor run ios --no-open`. To configure device signing, open `ios/App/App.xcworkspace` in Xcode.

### Grant permissions

Grant location and activity permissions (choose "Always Allow" for location).

### Start tracking

Press `Start tracking` button.

To see the device on a map, open the [HyperTrack dashboard](https://dashboard.hypertrack.com/).

## Support

Join our [Slack community](https://join.slack.com/t/hypertracksupport/shared_invite/enQtNDA0MDYxMzY1MDMxLTdmNDQ1ZDA1MTQxOTU2NTgwZTNiMzUyZDk0OThlMmJkNmE0ZGI2NGY2ZGRhYjY0Yzc0NTJlZWY2ZmE5ZTA2NjI) for instant responses. You can also email us at help@hypertrack.com
