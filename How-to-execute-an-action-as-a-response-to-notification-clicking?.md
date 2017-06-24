# There is two complementary ways you can do it.

## If the app is already open:
Use the FCMPlugin.onNotification method to capture this as an event.

[Click here for details.](https://github.com/andrehtissot/cordova-plugin-fcm-with-dependecy-updated#receiving-push-notification-data)

## If the app hasn't opened yet:
On the app load, call the method `getLastNotificationTappedData`
