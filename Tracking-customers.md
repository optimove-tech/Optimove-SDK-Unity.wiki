## Difference between Visitors & Customers

### Visitor
- Once the user has downloaded the application and the the SDK has run for the first time, the user is considered a *visitor*, i.e., an unidentified visitor
- This visitor id is created by the Optimove SDK for each user who enters your application

To get the visitor id of a user use `GetVisitorId` method:
```C#
string visitorId = Optimove.Shared.GetVisitorId();
```

### Customer
- Once the user creates an account or logs in to the application and receives your application's unique identifier, they become customers
- This customer ID (also known as SDK ID) is also your Optimove's customer's unique identifier (e.g email address, numeric id, etc)
- All user's visitor data will be stitched to their unique customer ID once recognized

## Important Information   
- This SDK ID is also your Optimove's customer's unique identifier (e.g email address, numeric id, etc)
- Your Optimove customer unique identifier is sent to Optimove on the daily customer transfer
- Any SDK ID that does not correspond/match your Optimove customer unique identifier (Customer ID) due to faulty/unrecognized SDK IDs will not be tracked 
- If you do not know your Optimove customer unique identifier, please contact your Optimove Point of Contact

## Send customer ID to Optimove When

- Upon user account creation/login
- Newsletter signup
- Guest checkout

## Stitching visitors to customers
Once the user successfully creates an account, they become a recognized customer.
Use one of the following functions accordingly:

- `SetUserId` method and pass the `User Id` when an **"email address" is not** available:

```C#
Optimove.Shared.SetUserId("YOUR_CUSTOMERS_USER_ID");
```

- `RegisterUser` method and pass the `User Id` when an **"email address" is** available:

```C#
Optimove.Shared.RegisterUser("YOUR_CUSTOMERS_USER_ID", "YOUR_CUSTOMERS_EMAIL");
```

To detach a user from his registration use `SignOutUser` method:
```C#
Optimove.Shared.SignOutUser();
```

> **Important Note:** We recommend apps to send the SDK the `User Id` **every time** the app starts. It increases the chances of successful tracking of already existing end users. The SDK blocks multiple calls with the same `User Id` and/or `Email`, so it's perfectly safe to call `SetUserId`/`RegisterUser` every time the app starts.

## Encrypting SDK ID
If you will be sending an encrypted SDK ID, please follow the steps in [Reporting encrypted CustomerIDs](https://github.com/optimove-tech/Reporting-Encrypted-CustomerID)
s
## Sending emails only to Identified Visitors (none customers)
To send emails to users who are not customers, call the `SetUserEmail` method accordingly:
```C#
Optimove.Shared.SetUserEmail("YOUR_CUSTOMERS_EMAIL");
```


> **Important Note:** The SDK blocks multiple calls with the same `Email`, so it's perfectly safe to call `SetUserEmail` every time the app starts.
