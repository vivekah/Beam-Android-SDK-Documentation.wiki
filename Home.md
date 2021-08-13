# Beam Android SDK - Quickstart Guide
## What's Beam?

The Beam SDK enables brands to connect with their customers over shared values, not transactional discounts, to build stronger loyalty. The integration achieves this by providing functionality for customers to donate part of each order to a nonprofit that they choose while checking out, at no extra cost. Customers love that they have a free way to give back to causes that matter to them and feel a deeper connection to brands that provide a sense of community around shared purpose, resulting in higher purchase frequency and average order value.

For more information on what we do, visit our [website](https://beamimpact.com/)!

## Support
* Please feel free to reach out regarding any issues or feedback about the Android SDK -  <kesean@beamimpact.com>

## Pre-Styling to Reduce Dev Time
Note: Our integration is designed to be as lightweight as possible, and Beam’s development team can further reduce development time by sharing a custom, pre-packaged theme ID specific to only your brand. The theme will reflect all configurations to align the styling of each Beam widget to the custom UI/UX we’ve aligned on in advance. This eliminates the need for any development time on your team’s end for configuration and simplifies the development process to 3 steps, which can typically be implemented in just 1-2 days:

Please contact us at alex@beamimpact.com if you're interested in pursuing this approach.

## Requirements
* Android 4.4 (API level 19) or above
* Beam Api Key (provided by Beam)

## Getting Started
1. Add the Beam Android SDK to your project.

   [![](https://jitpack.io/v/vivekah/beam_android_sdk.svg)](https://jitpack.io/#vivekah/beam_android_sdk)

```gradle

//project level build.gradle file
allprojects {
	repositories {
	     maven { url 'https://jitpack.io' }
      }
}
```

```gradle

//app level build.gradle file
dependencies {
               implementation 'com.github.vivekah:beam_android_sdk:1.1.4'
	}
```

2. Initialize the [Beam SDK Builder function](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#beammanagerbuilder) in your Application class, this is necessary to set up the SDK as soon as possible.

```kotlin
 BeamManager.Builder()
            .init(applicationContext, "") //add ApiKey here
            .setEnvironment(BeamManager.BeamEnvironment.STAGING)
            .build()
```
3. Initialize the Beam API. This must be initialized before calling our public functions.

```kotlin

val beam = Beam.getInstance(this.applicationContext)
```

4. Register your user with Beam, in order to retrieve their Beam UID.

```kotlin
val email = "stephenhawking@gmail.com"
        val first = "Stephen"
        val last = "Hawking"

        //create the BeamUserRequest - email or phone number are required fields, must have either one
        val registerUserRequest = BeamUserRequest(firstName = first, lastName = last, email = email)

        //call registerUser method with the created BeamUserRequest
        beam.registerUser(registerUserRequest, {
                //Successful callback
                //store the Beam userId - in storage, preferably a database or a backend
                storeBeamUidForLaterUse(it)

               //perform any action you need after a successful registration or login
                launchHomeScreen()

            }, {
                //Unsuccessful callback
                //Handle known Beam Exceptions
                handleBeamException(it)
            })
        }
```

5. Add the [Nonprofit Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#nonprofit-widget) to your view's xml file. (This step introduces our Nonprofit Widget - Skip to the end, if this widget has been integrated successfully already)

```xml
<com.beamimpact.beamsdk.widgets.BeamNonprofitWidget
        android:id="@+id/client_beam_nonprofit_widget"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        />
```

6. Retrieve a reference to the Nonprofit widget's view that was added to your view's xml.

```kotlin
val beamNonprofitView = findViewById(R.id.client_beam_nonprofit_widget)
```
7. Take the Nonprofit widget view reference and make a call to the _**getNonProfit()**_ function.

```kotlin
beamNonprofitView.getNonProfit(lifecycle, BeamNonProfitRequest(userId, storeId))
```
8. Initialize and set the Nonprofit widget listener.

```kotlin
val listener = object : BeamNonprofitWidget.OnNonprofitListener {

            override fun onMatchDonationSelected(matchedDonationAmount: Double?) {

                //if a user has matching abilities unlocked, they're able to check this option. Once it's checked, you'll receive the match 
                //amount returned here
                handleMatchDonation(matchedDonationAmount)
            }

            override fun onNonprofitCheckoutSuccess(transactionId: Int) {

                //a user's checkout is completed successfully - returns a transactionId
                storeTransactionId(transactionId)
            }

            override fun onNonprofitError(error: Throwable) {

                //any exceptions that may occur, will return here. Also, in lower environments logs are enabled by default and they will be 
                //shown in your log console
                handleError(error)
            }

            override fun onNonprofitDataLoaded(isDataAvailable: Boolean) {

                //Optional - lets you know if data is ready for the widget
                handleLoading(isDataAvailable)
            }
        }

beamNonprofitView.setImpactListener(listener)
```
9. Report the shopping cart total to the SDK. (Use the "beamNonprofitView" view object created in step 6 above)

```kotlin
beamNonprofitView.updateCart(cartTotal: Double)
```
10. Let the SDK know that the checkout flow is completed. We need to know this in order create the transaction on our backend. (Use the "beamNonprofitView" view object created in step 6 above)

```kotlin
beamNonprofitView.completeCheckout()
```
11. Add the [Impact Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#impact-widget) to your desired view's xml. (This step introduces our Impact Widget - Skip to the end, if this widget has been integrated successfully already)

```xml

<com.beamimpact.beamsdk.widgets.BeamImpactWidget
        android:id="@+id/client_beam_impact_widget"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        />
```

12. Retrieve a reference to the Impact widget's view that was added to your view's xml.

```kotlin
val beamImpactView = findViewById(R.id.client_beam_impact_widget)
```
13. Take the Impact widget view reference and make a call to the _**getImpact()**_ function.

```kotlin
beamImpactView.getImpact(lifecycle, BeamImpactRequest(userId))
```

14. Finally, initialize and set the Impact widget listener.

```kotlin

val callback = object : BeamImpactWidget.OnImpactListener {

            override fun onImpactError(error: Throwable) {

                //handle known Beam Exceptions that occurs during usage of the widget
                handleBeamException(error)
            }

            override fun onMakeImpactSelected() {
                //This function is only used for user's who haven't had any previous donations (no impact).
                //When a user has made a previous donation, they will see a "stateful" version of the widget, which includes the last 
                //supported Nonprofit with its description and the user's personal impact visualized into a progress bar.
                //Optionally, add functionality here - for example, you can direct a user to a create order screen or anything of that sort.

                redirectUserToCreateOrderScreen()
            }

        }

beamImpactView.setImpactListener(callback)
```

For a more comprehensive look at the Beam Android SDK, take a look at our [Beam Widgets](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#beam-widgets), [Beam Functions](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Functions#beam-functions), and [Use Cases](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Use-Cases#use-cases).