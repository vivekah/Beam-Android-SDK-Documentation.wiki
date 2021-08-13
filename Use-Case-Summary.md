In this guide, we go over common use cases that relate to our Beam Android SDK.

## Nonprofit
This section describes the use cases for Nonprofit related SDK widgets and functions.

### Nonprofit Widget
* Where: Order Checkout
* What: Customer can "favorite" (or select) 1 of max 4 nonprofits from the dialog that is shown. If a favorite has been set (during prev. purchase) customer will see a populated widget view instead.
* How: [Nonprofit Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#nonprofit-widget)

### Nonprofit Dialog (with Transactions)
* Where: After Order Checkout
* What: Customer can "favorite" (or select) 1 of max 4 nonprofits from the dialog that is shown. This is a decoupled dialog from the Nonprofit widget, a transaction is logged once a Customer selects a nonprofit.
* How: [Nonprofit Dialog (with Transactions)](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#nonprofit)

### Nonprofit Dialog (without Transactions)
* Where: Before Order Checkout
* What: Customer can "favorite" (or select) 1 of max 4 nonprofits from the dialog that is shown. This is a decoupled dialog from the Nonprofit widget, a transaction is **not** logged once a Customer selects a nonprofit - only once Customer completes the check out process.
* How: [Nonprofit Dialog (without Transactions)](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#nonprofit)

## Impact
This section describes the use cases for Impact related SDK widgets, widget tabs, and functions. 

### Impact Widget - **My Impact tab**
* Where: Profile or Order Confirmation
* What: Customer sees a progress bar tracking their progress towards a personal goal (e.g., funding 20 seedlings for a local urban farm)
* How: [Impact Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#impact-widget)

### Impact Widget - **Community Impact tab**
* Where: Profile or Order Confirmation
* What: Customer sees a progress bar tracking the community's progress towards a collective goal (e.g., funding 1,000 pounds of produce for local families)
* How: [Impact Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#impact-widget)

### Impact Dialog
* Where: Profile, Order Confirmation, or Anywhere
* What: Customer sees a dialog that shows both the progress tracking of a community's & personal goal. This is a decoupled dialog from the Impact widget
* How: [Launch Impact Dialog Function](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#impact-dialog)

## Transaction
This section describes the use cases relating to our Transaction function.

### Cancel Transaction
* Where: Order History, Profile
* What: In the case of a Customer needing an order to be canceled or refunded, you can remove the transaction that was made
* How: [Cancel Transaction Function](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#transactions)

## User Account
This section describes the use cases relating to User Accounts.

### Register User Account
* Where: User login, registration, or anytime you need the User's Beam UserId
* What: The User's Beam UserId is required for most of the SDK widgets and functions
* How: [Register User Function](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#user-registration)

### Delete User Account (Soft Delete)
* Where: User Account Deletion (Soft Delete)
* What: The User would like to delete their account but not permanently 
* How: [Delete User Function](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#user-registration)

### Delete User Account (Hard Delete)
* Where: User Account Deletion (Hard Delete)
* What: The User would like to delete their account permanently including any data
* How: [Delete User Function](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#user-registration)