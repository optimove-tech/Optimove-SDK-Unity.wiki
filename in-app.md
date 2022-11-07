## Enabling In-App Messages

As mentioned in the initialization section In-App messaging is configured during initialization.

Your `optimove.json` file should look something like this:

```json
{
  "optimoveCredentials": "YOUR_OPTIMOVE_CREDENTIALS",
  "optimobileCredentials": "YOUR_OPTIMOVE_MOBILE_CREDENTIALS",
  "inAppConsentStrategy": "in-app-disabled|auto-enroll|explicit-by-user",
  "deferredDeepLinkingHost": "<YOUR_SUBDOMAIN>.lnk.click"
}
```

Setting `inAppConsentStrategy` to `auto-enroll` will automatically enroll all your app users to be reachable by In-App messages, the SDK will automatically present and track opens.

Setting `inAppConsentStrategy` to `explicit-by-user` will give you the option to manually control the consent of a user. You can control the consent by calling the following method:

```C#
Optimove.Shared.InAppUpdateConsent(true);
```

## Deep-linking for In-App

The following sample code shows how to use Optimove to control the in-app buttons:

```C#
Optimove.Shared.SetInAppDeeplinkHandler((InAppButtonPress buttonPress) => {
    // Called when a user taps on an in-app button
});
```

## Using the In-App Inbox

In-app messages can optionally be persisted in a user-level inbox for later retrieval. This allows you to build features such as loyalty rewards or expiring coupons into your app. Regardless of whether they are stored in the inbox, the maximum amount of in-apps stored on a device is 50 (the oldest messages exceeding this limit will be evicted).

### Retrieve messages

To retrieve a list of messages from the user's inbox and present the first in the list, see the following example:

```C#
List<InAppInboxItem> items = Optimove.Shared.InAppGetInboxItems();
```

### Mark as read

To mark a single or all inbox messages as read:

```C#
//single
 int targetId = 0(for example); 
 List<InAppInboxItem> items = Optimove.Shared.InAppGetInboxItems();
        foreach (var item in items) {
            if (item.Id == targetId){
                bool result = Optimove.Shared.InAppMarkAsRead(item);
                break;
            }
        }

//all
Optimove.Shared.MarkAllInboxItemsAsRead();
```

### Delete message

You can also delete an in-app message from inbox:

```C#
        int targetId = 0 (for example);
        List<InAppInboxItem> items = Optimove.Shared.InAppGetInboxItems();
        foreach (var item in items) {
            if (item.Id == targetId){
                bool result = Optimove.Shared.InAppDeleteMessageFromInbox(item);
                break;
            }
        }
```

### Inbox updated handler

In order to be notified when inbox changes you may set up a handler. The handler fires on the UI thread when one of the following happens to an in-app with an inbox configuration:

- message fetched from server
- message opened
- message marked as read
- message deleted
- message evicted (expires or limit of stored messages exceeded)

You can use it as follows:

```C#
Optimove.Shared.SetOnInboxUpdatedHandler(() => {
   //handle
});
```

### Get inbox summary

You can retrieve an inbox summary as follows:

```C#
 Optimove.Shared.GetInboxSummaryAsync((InAppInboxSummary summary) => {
            //use summary
        });
```