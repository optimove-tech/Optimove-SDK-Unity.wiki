# Configuration

Optimove SDK provides all functionality to handle push registration & notifications using FCM and APNS.

## ************** Android **************

To integrate into your Android project, you have to complete the following steps:

### Set up a Firebase Project & enable FCM

Set up an [FCM project](https://firebase.google.com/docs/cloud-messaging/) and configure push for your app.

Optimove requires a service account to execute campaigns for your FCM project. This service account should contain a custom role with just one permission - `cloudmessaging.messages.create` (you can read about custom roles [here](https://cloud.google.com/iam/docs/understanding-custom-roles), about this specific permission [here](https://firebase.google.com/docs/projects/iam/permissions#messaging))

Follow these steps to generate this key:

1. Go to your Google Cloud Platform console
2. Navigate to IAM  & Admin
3. Navigate to Roles
4. Click on "Create Role" at the top
5. Fill the fields (As a name you can choose something like 'Optimove FCM')
6. Click on "Add Permissions"
7. Search for `cloudmessaging.messages.create` and choose it
8. Click create
9. Navigate to Service Accounts
10. Click on "Create Service Account" at the top
11. Select the custom role you created in 8
12. Click done
13. Click on the service account you generated
14. Generate a key to this service account

If you have multiple App projects (for example, one for production and one for staging), you must perform this step for each project.

> Please note it is the Google Service Account private key JSON file that needs to be uploaded to your mobile UI, not the Google Services JSON file you include in your app project.

### Configure Push in your Mobile Marketing UI

Access your Mobile Marketing UI and select your app, then select Messaging, Configuration.

On the "Mobile Push" tab, click the cog icon in the row for Android and in the popup when prompted enter the credentials for FCM.

### Update your Unity project

 1. Add `google-services.json` file from your Firebase app 'General' settings to the `/Assets/OptimoveConfigFiles` folder of your Unity 
   project.
 2. in the `/Assets/Plugins/Android/baseProjectTemplate.gradle` file uncomment: 
```groovy 
 // classpath 'com.google.gms:google-services:4.3.14' 
```

 3. in the `/Assets/Plugins/Android/launcherTemplate.gradle` file uncomment:
```groovy
 // implementation platform('com.google.firebase:firebase-bom:28.2.0')
 // implementation 'com.google.firebase:firebase-messaging'

 ...
        
 // apply plugin: 'com.google.gms.google-services'
```

## ************** iOS **************


## ************** C# Unity scripts **************

To register for push notifications call 
```C#
Optimove.Shared.PushRegister();
```

The following sample code shows how to use Optimove to handle push notifications.

```C#
Optimove.Shared.SetPushOpenedHandler((PushMessage push) => {
    // Called when a user taps on a push notification or its action buttons
});

Optimove.Shared.SetPushReceivedHandler((PushMessage push) => {
    // Called when a push is received with your app in the foreground
});
```
To unregister from push notifications call
```C#
Optimove.Shared.PushUnregister();
```