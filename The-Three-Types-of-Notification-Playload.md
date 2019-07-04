## Firebase Cloud Messaging
Today, the notification is mainly done through FCM.

Which can have its payload configured as:
1. Notification Message
2. Data Message
3. Notification with Data Message


## Notification Message

This is the simplest:
```JSON
{
  "message":{
    "token":"WIHWIFHE:F2HF389H9F3SSHD839H2...",
    "notification":{
      "title":"Title of the message",
      "body":"Message body"
    }
  }
}
```

For this, there is no app control until the user click on it.

The OS will receive the notification payload, display it.

The app will only get informed of this notification when the user click on the notification, which for this plugin ([cordova-plugin-firebase-extended-notification](https://github.com/andrehtissot/cordova-plugin-firebase-extended-notification)) is way too late.


## Data Message

This is the one this plugin benefits from.

As the examples given on the readme, like:

```JSON
{
  "to" : "bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1...",
  "data" : {
    "dataValuesToGetWhenClickedOn" : 111,
    "notificationOptions" : {
      "id" : 4,
      "title" : "Title test",
      "text" : "Test message",
      "smallIcon" : "drawable/icon",
      "largeIcon" : "https://avatars2.githubusercontent.com/u/1174345?v=3&s=96",
      "autoCancel" : true,
      "vibrate": [200,300,200,300],
      "color": "0000ff",
      "headsUp": true,
      "sound": true
    }
  }
}
```

In this case, the OS will receive the notification payload, and inform the app of this notification right away.
The app, then, with the payload, will display the notification as intended by the plugin.

Once the user clicks on the notification, the app will be informed again of this notification, but this time with the 
values sent as `dataValuesToGetWhenClickedOn`.

## Notification with Data Message

For this type of payload, it is quite tricky, as it may behave as either of the other two.

Behaving as "Notification Message" if the app is on the background, and as "Data Message" if the is on the foreground.

As this makes the whole experience inconsistent for this plugin, it is not recommended.

Example:
```JSON
{
  "message":{
    "token":"WIHWIFHE:F2HF389H9F3SSHD839H2...",
    "notification":{
      "title":"Title of the message",
      "body":"Message body"
    },
    "data" : {
      "some key" : "Some value",
    }
  }
}
```


## The unfortunate part: IOS support

On IOS, if the app is on foregrounded (opened) or in the background (minimised), the "Data Message" notifications are ignored and the app is not informed of it at all.

For this reason, this plugin does not support IOS.

If your project requires both IOS and Android builds (main reason for Cordova) and you want to use this plugin, it is necessary that you send two different payload types:
1. For Android: The rich "Data Message" with the plugin display parameters;
2. For IOS: The simple "Notification Message" with only the basic `title` and `body` parameters.

You can make use of [Topics](https://github.com/andrehtissot/cordova-plugin-firebase-extended-notification/wiki/How-To-Send-A-Notification-To-All-Users-(Topics)) to help with the trouble, but you will still need to send different payloads depending on the device OS.

## Source

https://firebase.google.com/docs/cloud-messaging/concept-options

https://stackoverflow.com/questions/38166203/ios-data-notifications-with-fcm