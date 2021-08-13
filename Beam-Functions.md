## Beam Functions
Beam's Android SDK has a number of public functions that are either needed in order to utilize the library as intended or provides a level of convenience.
### BeamManager.Builder()
The BeamManager Builder function is a vital function that should be called at your app's initialization in order to correctly set global settings for the SDK.
* **init(context: Context, apiKey: String)** - Initializes SDK with client's application context & api key
* **setEnvironment(env: BeamManager.BeamEnvironment)** - Sets the current SDK environment with the BeamEnvironment Enum
    * BeamManager.BeamEnvironment - Enum that has options for the STAGING or PRODUCTION environment, logging is disabled in higher environments.

```kotlin

//enum examples
enum class BeamEnvironment {
        STAGING,
        PRODUCTION
    }
```
* **setGradientColors(colors: IntArray)** - Sets the custom gradient theme colors for any gradient background throughout widgets in the SDK (_Hint: Technically, you can make this "gradient" one solid color by providing the same color in the IntArray_)

```kotlin

val customGradientColors = intArrayOf(ContextCompat.getColor(applicationContext, R.color.colorPrimaryDark), ContextCompat.getColor(applicationContext, R.color.colorPrimaryDark))

```
* **setWidgetFont(customFonts: BeamManager.BeamFonts, fontLocation: BeamManager.BeamFontLocation)** - Sets the custom font for the SDK's widgets.

    * BeamManager.BeamFontLocation - Enum that has options for the ASSETS or RESOURCES folder locations for your custom fonts.
    * BeamManager.BeamFonts - Class that lets you tell us your custom font file names so that we can locate them. Always include the file extension type. see example code below.

```kotlin

val customFonts = BeamManager.BeamFonts().apply {
            setRegularFont("Poppins-Regular.ttf")
            setBoldFont("Poppins-Bold.ttf")
            setSemiBoldFont("Poppins-SemiBold.ttf")
        }    
```    
* **setUpNavigationButton(upNavigationImageFile: String)** - Sets the file name for the custom Up Navigation button the SDK should use. Always include the file extension type. **Image File Types supported: JPG, PNG, WebP, Android Vector (xml)**. See example below.

```kotlin
setUpNavigationButton("custom_up_navigation.xml")
```

**See an example snippet below:**

```kotlin

BeamManager.Builder()
            .init(applicationContext, "")
            .setEnvironment(BeamManager.BeamEnvironment.STAGING)
            .setUpNavigationButton("custom_up_navigation.xml")
            .setGradientColors(customGradientColors)
            .setWidgetFont(customFonts, BeamManager.BeamFontLocation.ASSETS)
            .build()
```
### Initialize Beam API
Must be initialized before calling the following public functions below.

```kotlin

val beam = Beam.getInstance(this.applicationContext)
```

### User Registration
The User Registration functions are important and should be called after a user signs into your app or when needing to delete a user.
* **registerUser(userRequest: BeamUserRequest, successAction: (String) -> Unit, errorAction: (Throwable) -> Unit)** - Registers a user with Beam and if successful, **returns the user's Beam UID (String)**. If unsuccessful, a Beam Exception will be returned.
    * successAction - is a success callback that can be configured with any function you'd like triggered when a success is returned.
    * errorAction - is an error callback that can be configured with any function you'd like triggered when an error is returned.

```kotlin

//create the BeamUserRequest
val registerUserRequest = BeamUserRequest(firstName = first, lastName = last, email = email)

//call registerUser method with the created BeamUserRequest
beam.registerUser(registerUserRequest, {

                //Success callback
                //store the Beam userId - in storage, preferably a database or a backend
                sharedPreferences.edit()
                    .putString("user_id", it)
                    .apply()

                (activity as SignUpLoginActivity).launchMainActivity()

            }, {
                
                //Error callback
                //Handle known Beam Exceptions
                this@SignInFragment.activity?.showToast("Exception Error: ${it.message}")
            })
```
* **deleteUser(userId: String, hardDelete: Boolean?, successAction: () -> Unit, errorAction: (Throwable) -> Unit)** - Deletes a user account with Beam.
    * userId - the user's Beam UID
    * hardDelete - optional boolean field that defaults to false, this decides if a user should be hard deleted or soft deleted from Beam.
    * successAction - is a success callback that can be configured with any function you'd like triggered when a success is returned.
    * errorAction - is an error callback that can be configured with any function you'd like triggered when an error is returned.

```kotlin

//hardDelete is an optional boolean
beam.deleteUser(userId, hardDelete, {

            //Success callback
            logOut()
        }, {

            //Error callback
            //handle known Beam Exceptions
            this.showToast("Exception Message: ${it.message}")
        })
```

### Nonprofit
This is a decoupled nonprofit picker dialog with transactions (transactions are made as soon as a user selects a nonprofit) or none, usually used when wanting to have more control over when the dialog shows for a 1st time new user. Use this to allow users to make an impact post checkout. For example, [the non custom usage of the Nonprofit widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#nonprofit-widget) automatically opens this dialog for users who have yet to make an impact (1st or new users) with Beam. This can be used instead.
* **showNonprofitDialog(view: View, beamNonprofitDialogRequest: BeamNonprofitDialogRequest, successAction: (Int) -> Unit, errorAction: (Throwable) -> Unit)** - This is a decoupled nonprofit picker dialog with transactions (transactions are made as soon as a user selects a nonprofit). Use this to allow users to make an impact post checkout.
    * View - This is the screens RootView.
    * BeamNonprofitDialogRequest - This is the data model needed to successfully call the dialog view. Requires the user's Beam UID, StoreId, and Cart total.
    * successAction - is a success callback that **returns the transactionId (Int)** and can be configured with any function you'd like triggered when a success is returned.
    * errorAction - is an error callback that **returns a Beam Exception** and can be configured with any function you'd like triggered when an error is returned.

```kotlin

beam.showNonprofitDialog(contentView, BeamNonprofitDialogRequest(userId, "1", 8.125, false), {
                    Timber.i("Success! Transaction id: $it")
                }, {
                    Timber.i("Unable to launch nonprofit dialog w/ transaction. Error: $it")
                })
```
* **showNonprofitDialogBeforeCheckout(view: View,  beamNonprofitDialogRequest: BeamNonprofitDialogBeforeCheckoutRequest, successAction: (Int) -> Unit, errorAction: (Throwable) -> Unit)** - This is a decoupled nonprofit picker dialog without transactions (transactions are NOT made as soon as a user selects a nonprofit, only after checking out with the [Nonprofit Widget]((https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#nonprofit-widget)). Use this to allow users to choose a Nonprofit before going into their cart.
    * View - This is the screens RootView.
    * BeamNonprofitDialogBeforeCheckoutRequest - This is the data model needed to successfully call the dialog view. Requires the user's Beam UID, StoreId.
    * successAction - is a success callback that **DOES NOT return the transactionId** and can be configured with any function you'd like triggered when a success is returned.
    * errorAction - is an error callback that **returns a Beam Exception** and can be configured with any function you'd like triggered when an error is returned. 

```kotlin

beam.showNonprofitDialogBeforeCheckout(contentView, BeamNonprofitDialogBeforeCheckoutRequest(userId, "1"), {
                    Timber.i("Success!")
                }, {
                    Timber.i("Unable to launch nonprofit dialog w/o transaction. Error: $it")
                })
```
### Impact Dialog
This is a decoupled Impact dialog, usually used when wanting control when to display the Impact dialog for a user. Instead of depending on the [Impact Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#impact-widget), this can be used to display a user’s personal impact and community impact.
* **showImpactDialog(view: View, beamImpactDialogRequest: BeamImpactDialogRequest, successAction: () -> Unit, errorAction: (Throwable) -> Unit)** - Call this to display a decoupled Impact dialog separate from the [Impact Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Beam-Widgets#impact-widget)
    * View - This is the screens RootView.
    * BeamImpactDialogRequest - This is the data model needed to successfully call the dialog view. Requires the StoreId, optionally the Beam UID. **If the Beam UID is omitted, a user will be unable to view their personal progress.**
    * successAction - is a success callback that can be configured with any function you'd like triggered when a success is returned.
    * errorAction - is an error callback that **returns a Beam Exception** and can be configured with any function you'd like triggered when an error is returned.

```kotlin

Beam.getInstance(this.applicationContext).showImpactDialog(this.rootView,
                    BeamImpactDialogRequest(userId, shouldCapitalizeTabHeaderText = true), 
{
//Success Callback
   this.showToast("Success")
},
{

//Error Callback
this.showToast("Unable to launch impact dialog. Error: $it")
})
```  
### Transactions
Manages transactions made by Beam
* **cancelTransaction(transactionId: Int, successAction: () -> Unit, errorAction: (Throwable) -> Unit)** - Call this to cancel the transaction associated with a cancelled order
    * transactionId - the transactionId that is associated with a transaction that needs to be deleted
    * successAction - is a success callback that can be configured with any function you'd like triggered when a success is returned.
    * errorAction - is an error callback that **returns a Beam Exception** and can be configured with any function you'd like triggered when an error is returned. 

```kotlin

beam.cancelTransaction(transactionId, {

            //Success callback
            //store the transactionId - in storage, preferably a database or a backend
            this.showToast("Cancel Transaction Success")
            sharedPreferences.edit().putInt("transaction_id", 0).apply()
        }, {

            //Error callback
            //handle known Beam Exceptions
            this.showToast("Exception Message: ${it.message}")
        })
```
### Subscription Management
**Must be called during the Android Lifecycle OnStop()** to deregister and clean up any lingering Beam Api resources for better memory management. Should be used in association with the above public Beam functions
* **clearSubscriptions()** - Frees up any resources used with the public functions.