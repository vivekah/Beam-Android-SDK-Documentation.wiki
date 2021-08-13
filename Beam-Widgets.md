## Beam Widgets
Beam's Android SDK has two widgets that provide most functionality offered in the library, the Nonprofit and Impact widgets can be integrated in any view in your application. _Please note, our widgets has limited support around programmatically initializing them, we are working towards adding this support later. For the time being, any view attributes must be added via the xml code._

### Nonprofit Widget
The Nonprofit Widget provides your users the ability to select a Nonprofit of their choice to support. They're also able to make changes to a previous Nonprofit selection and support a different Nonprofit organization. In order to integrate this widget successfully, view the steps outlined below.

**1. Add the Nonprofit widget to your view's xml**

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
**2. Retrieve a reference to the Nonprofit widget's view that was added to your view's xml**

```kotlin
val beamNonprofitView = findViewById(R.id.client_beam_nonprofit_widget)
```
**3. Take the Nonprofit widget view reference and make a call to the _**getNonProfit()**_ function**. This function essentially initializes the widget's data, during an ideal time within Android's lifecycle. This is why we require both your app's Activity lifecycle and a data model that require the user's Beam UID and the Store Id.

```kotlin
beamNonprofitView.getNonProfit(lifecycle, BeamNonProfitRequest(userId, storeId))
```
* **userId** - String type that represents your user's Beam UID
* **storeId** - String type that represents your store's identifier (this is usually provided to you by Beam, once the integration begins)

**4. Initialize and set the Nonprofit widget listener.** This is important since this listener provides necessary data that can be used with other Beam functions, useful exceptions that may occur, and a place to add proper handling of actions once the checkout process is successful or unsuccessful or if a user decides to match the donation. Please note: This listener will send data at multiple points, it’s best to store the last most recent data before completing your checkout flow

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

                //lets you know if data is ready for the widget
                handleLoading(isDataAvailable)
            }
        }

beamNonprofitView.setImpactListener(listener)
```
**5. Report the shopping cart total to the SDK**

```kotlin
beamNonprofitView.updateCart(cartTotal: Double)
```
**6. Let the SDK know that the checkout flow is completed. We need to know this in order create the transaction on our backend**

```kotlin
beamNonprofitView.completeCheckout()
```


**Examples of the Nonprofit Widget in various states based on match donation ability and customizations.** 

(_Please Note: This Nonprofit Widget is an non custom widget and it can be customized but is a bit more limited. Here is more information on available attributes that can be altered for the [Nonprofit Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Widget-XML-Attributes#nonprofit-attributes-custom--non-custom)._)

[[https://user-images.githubusercontent.com/39916933/107083825-324ba000-67c4-11eb-9e5f-52de805477ae.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107081581-ee0ad080-67c0-11eb-8539-ef13327810e7.jpg|width=200px]]

**Examples of the Nonprofit Widget's Nonprofit Dialog that is launched by the _change_ button**

[[https://user-images.githubusercontent.com/39916933/107080932-eeef3280-67bf-11eb-8885-3b2c34b507b8.jpg|width=200px]]

### Impact Widget
The Impact Widget provides your users the ability to view personal and community based impact. As a dynamic widget, this view has 2 different states based on if a user has made donations or not. Impact is shown as progress bars, the user can see how far along the community or even themselves are towards reaching the end of their goal. 

* **Impact Widget Stateless** - This version of the Impact widget is only shown for user's who haven't had any previous donations (no impact). This view also has additional functionality:
  * **Make an Impact button** - This button can optionally be used to redirect user's to an order screen, where they can add items to their cart and go through the checkout process. Otherwise, this button will only show the user the community's impact. 
* **Impact Widget Stateful** - This version of the Impact widget is only shown for user's who have made previous donations in the past. The widget provides your users the ability to view the last supported Nonprofit's Name, Impact description, and the user's personal impact progress visualized into a progress bar. This view also has additional functionality:
  * **See More of your Impact button** - Takes the user to a Impact dialog that shows two tabs, a user's personal impact tab and the brand's community impact tab. The user's personal impact tab shows all previously supported Nonprofits and their progress visualized into progress bars. The community impact tab shows all the Nonprofits for the Brand and the community's impact progress visualized into progress bars as well.

**1. Add the Impact widget to your view's xml**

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

**2. Retrieve a reference to the Impact widget's view that was added to your view's xml**

```kotlin
val beamImpactView = findViewById(R.id.client_beam_impact_widget)
```

**3. Take the Impact widget view reference and make a call to the _**getImpact()**_ function**. This function essentially initializes the widget's data, during an ideal time within Android's lifecycle. This is why we require both your app's Activity lifecycle and a data model that require the user's Beam UID.

```kotlin
beamImpactView.getImpact(lifecycle, BeamImpactRequest(userId))
```
* **userId** - String type that represents your user's Beam UID

**4. Finally, initialize and set the Impact widget listener.** This is important since this listener provides necessary data that provides useful exceptions that may occur and a place to add proper handling of actions once the user selects a specific action.

```kotlin

val callback = object : BeamImpactWidget.OnImpactListener {

            override fun onImpactError(error: Throwable) {

                //handle known Beam Exceptions
                handleBeamException(error)
            }

            override fun onMakeImpactSelected() {

                //Optionally, add functionality here - for example, you can direct a user to a create order screen or anything of that sort.
                //This function is only used for user's who haven't had any previous donations (no impact).
                //When a user has made a previous donation, they will see a "stateful" version of the widget, which includes the last 
                //supported Nonprofit with its description and the user's personal impact visualized into a progress bar.
               
                redirectUserToCreateOrderScreen()
            }

        }

beamImpactView.setImpactListener(callback)
```  


**Examples of the Impact Widget in various states based on stateless, statefulness, and customizations of the widget itself.**

(_Please Note: The Impact Widget is an non custom widget and it can be customized but is a bit more limited. Here is more information on available attributes that can be altered for the [Impact Widget](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Widget-XML-Attributes#impact-attributes-custom--non-custom)._)

[[https://user-images.githubusercontent.com/39916933/107097276-98dbb880-67da-11eb-81d3-b587fbd9f4f1.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107097543-27503a00-67db-11eb-84c6-e6727c5a92f8.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107100082-4fdb3280-67e1-11eb-8b45-790af1380864.jpg|width=200px]]

**Examples of the Impact Widget's Dialog that is launched by the _See more of your Impact_ button click**

[[https://user-images.githubusercontent.com/39916933/107100009-26220b80-67e1-11eb-8e8c-73c7f83ae002.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107100020-2b7f5600-67e1-11eb-99e8-32cc151641fe.jpg|width=200px]]

### Custom Widgets (Nonprofit & Impact)
So far, this guide has provided details on how to integrate _non_ custom Nonprofit & Impact widgets. Based on feedback, we learned it was very useful for brands to have more control of various UI elements in our widgets to provide a more seamless and consistent look when users are navigating the Beam SDK widgets integrated within your app. This section discusses how to take advantage of customizing our widgets.

### Nonprofit Widget (Custom)
1. Enable customization by adding the below custom attribute in your Nonprofit's widget xml code, like below:

```xml

app:enable_custom_widget="true"
```

2. Finally add any of the available [custom Nonprofit attributes](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Widget-XML-Attributes#nonprofit-attributes-custom--non-custom), customize it to what works best for your app. For example, we decided we wanted to customize the Nonprofit widget's "Change" button's text color to our own app's theme color. See the example, below:

```xml
<com.beamimpact.beamsdk.widgets.BeamNonprofitWidget
                    android:id="@+id/client_beam_non_profit"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_margin="6dp"
                    app:enable_custom_widget="true"
                    app:custom_change_button_text_color="@color/colorPrimaryDark"
                    app:layout_constraintTop_toTopOf="parent"
                    app:layout_constraintStart_toStartOf="parent"
                    app:layout_constraintEnd_toEndOf="parent"
                    />
```

**Examples of the Custom Nonprofit Widget in various states based on match donation ability and customizations.** 

[[https://user-images.githubusercontent.com/39916933/107088691-578fdc80-67cb-11eb-9d09-501d58dc36c8.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107081556-e21f0e80-67c0-11eb-900e-4924da8add91.jpg|width=200px]]

**Examples of the Nonprofit Widget's Nonprofit Dialog that is launched by the _change_ button**

[[https://user-images.githubusercontent.com/39916933/107080932-eeef3280-67bf-11eb-8885-3b2c34b507b8.jpg|width=200px]]


### Impact Widget (Custom)

1. Enable customization by adding the below custom attribute in your Impact's widget xml code, like below:

```xml

app:enable_custom_widget="true"
```

2. Finally add any of the available [custom Impact attributes](https://github.com/vivekah/Beam-Android-SDK-Documentation/wiki/Widget-XML-Attributes#impact-attributes-custom--non-custom), customize it to what works best for your app. For example, we decided we wanted to customize the Impact widget's "Stateless" background color and "Non-Stateless" background color to our own app's theme colors. See the example, below:

```xml

    <com.beamimpact.beamsdk.widgets.BeamImpactWidget
            android:id="@+id/client_beam_impact_widget"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:enable_custom_widget="true"
            app:custom_stateless_widget_background_color="@color/colorPrimaryDark"
            app:custom_background_color="@color/colorPrimaryDark"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
    />
```

**Examples of the Custom Impact Widget in various states based on stateless, statefulness, and customizations of the widget itself.**

[[https://user-images.githubusercontent.com/39916933/107098225-bd389480-67dc-11eb-90c9-702e44913660.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107100091-536eb980-67e1-11eb-8731-cc488648362b.jpg|width=200px]] 

**Examples of the Impact Widget's Dialog that is launched by the _See more of your Impact_ button click**

[[https://user-images.githubusercontent.com/39916933/107100009-26220b80-67e1-11eb-8e8c-73c7f83ae002.jpg|width=200px]] [[https://user-images.githubusercontent.com/39916933/107100020-2b7f5600-67e1-11eb-99e8-32cc151641fe.jpg|width=200px]]