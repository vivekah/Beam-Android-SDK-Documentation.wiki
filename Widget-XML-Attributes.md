### Nonprofit Attributes (Custom & Non-Custom)
* **image_background: Boolean -**

    false or attribute omission indicates that we default to the provided custom gradient or our Beam gradient background 

    true indicates that we use the image of the previously nonprofit donated to as a background (if applicable)

* **card_corner_radius: Integer -**

    Integer sets the widget’s card corner radius, default value is 0
    (Note: Because of performance issues for Android API 21 and below - card corner radius is not supported for these devices.)

* **enable_custom_widget: Boolean -**

    Boolean to enable more customizations in the widgets. This attribute is      important to set if you’d like a lot more customizations that 
    we offer
    (Note: Any attribute that has “custom” in the front is dependent on this attribute - otherwise they won’t be applied to the view)

* **custom_progress_bar_color: Color -**

    Color that replaces all Beam default gradient colored progress bars in the specified widgets

* **custom_change_button_color: Color -**

    Color that customizes the custom widget’s “change” button background color

* **custom_change_button_text_color: Color -**

    Color that customizes the custom widget’s “change” button text color

* **custom_goal_text_color: Color -**
	
    Color that customizes the custom widget’s goal text color

* **custom_nonprofit_dialog_header_bottom_border_color: Color -**

    Color that customizes the custom widget’s nonprofit dialog view’s header bottom border line

* **show_new_user_nonprofit_dialog: Boolean -**

    Boolean is used in combination with the showNonprofitDialog() public function. Prevents the nonprofit picker dialog from automatically 
    showing to a user who hasn’t made an impact yet. After setting this, the user with no impact will only see the dialog when launching 
    showNonprofitDialog().

* **custom_enable_transaction_new_user: Boolean -**

    Boolean is used in combination with the showNonprofitDialogBeforeCheckout() public function. This is something that should be explicitly 
    enabled if you’d like to use the custom widget and have transactions applied normally (i.e. for all users). Also, this can be used in 
    combination with show_new_user_nonprofit_dialog attribute as well, if you’re already showing all users (new or not) the nonprofit dialog 
    before checkout then you’d want to set show_new_user_nonprofit_dialog to false to prevent it from showing again automatically.

### Impact Attributes (Custom & Non-Custom)

* **zero_state: String -**

    default or attribute omission indicates that we default to our Beam themed background image

    gradient indicates that we use the provided custom gradient colors as a background. If no gradient is provided, it falls back to our own 
    beam gradient colors

* **card_corner_radius: Integer -**

    Integer sets the widget’s card corner radius, default value is 0
    (Note: Because of performance issues for Android API 21 and below - card corner radius is not supported for these devices.)

* **enable_custom_widget: Boolean -**

    Boolean to enable more customizations in the widgets. This attribute is important to set if you’d like a lot more customizations that we 
    offer
    (Note: Any attribute that has “custom” in the front is dependent on this attribute - otherwise they won’t be applied to the view)

* **custom_impact_button_corner_radius: Integer -**

    Integer sets the widget’s impact button corner radius, default value 0

* **custom_impact_button_margin_start: Integer -**

    Integer sets the widget’s impact button margin start, default value 0

* **custom_impact_button_margin_end: Integer -**

    Integer sets the widget’s impact button margin end, default value 0

* **custom_impact_button_margin_top: Integer -**

    Integer sets the widget’s impact button margin top, default value 0

* **custom_impact_button_margin_bottom: Integer -**

    Integer sets the widget’s impact button margin bottom, default value 0

* **custom_progress_bar_color: Color -**

    Color that replaces all Beam default gradient colored progress bars in the specified widgets (only stateful Impact widget)
    (Note: The stateful Impact widget is only displayed when an user has donated to a Nonprofit before with the app)

* **custom_nonprofit_text_color: Color -**

    Color that customizes the nonprofit name in the “stateful” widget

* **custom_nonprofit_text_size: Integer -**

    Integer sets the “stateful” impact button’s text size, default value 22sp

* **custom_nonprofit_text_font: String -**

    String sets the “stateful” impact button’s text font to any fonts registered with the Beam SDK (at startup), options are: regular, bold, 
    semi_bold - default value is “bold”

* **custom_impact_button_text_color: Color -**

    Color that customizes the “stateful” impact button’s text color

* **custom_impact_button_text_size: Integer -**

    Integer sets the “stateful” impact button’s text size, default value 14sp

* **custom_impact_button_font: String -**

    String sets the “stateful” impact button’s text font to any fonts registered with the Beam SDK (at startup), options are: regular, bold, 
    semi_bold - default value is “bold”

* **custom_impact_button_color: Color -**

    Color that customizes the “stateful” impact button’s background color

* **custom_background_color: Color -**

    Color that customizes the “stateful” Impact widget’s background color 

* **custom_stateless_widget_button_corner_radius: Integer -**

    Integer sets the stateless widget button corner radius, default value 0

* **custom_stateless_widget_button_margin_start: Integer -**

    Integer sets the stateless widget button margin start, default value 0

* **custom_stateless_widget_button_margin_end: Integer -**

    Integer sets the stateless widget button margin end, default value 0

* **custom_stateless_widget_button_margin_top: Integer -**

    Integer sets the stateless widget button margin top, default value 0

* **custom_stateless_widget_button_margin_bottom: Integer -**

    Integer sets the stateless widget button margin bottom, default value 0

* **custom_stateless_widget_background_color: Color -**

    Color that customizes the Impact widget’s stateless background color
    (Note: The stateless impact widget is only displayed when an user has not donated to a Nonprofit before with the app)

* **custom_stateless_widget_button_text: String -**

    String that customizes the Impact widget’s stateless button text

* **custom_stateless_widget_button_text_size: Integer -**

    Integer sets the “stateful” impact button’s text size, default value 14sp

* **custom_stateless_widget_button_font: String -**

    String sets the “stateful” impact button’s text font to any fonts registered with the Beam SDK (at startup), options are: regular, bold, 
    semi_bold - default value is “bold”


* **custom_stateless_widget_button_text_color: Color -**

    Color that customizes the Impact widget’s stateless button text color

* **custom_stateless_widget_button_color: Color -**

    Color that customizes the Impact widget’s stateless button background color

* **custom_stateless_widget_header_text: String -**

    String that customizes the Impact widget’s stateless header text

* **custom_stateless_widget_header_text_size: Integer -**

    Integer sets the “stateful” impact button’s text size, default value 22sp

* **custom_stateless_widget_header_font: String -**

    String sets the “stateful” impact button’s text font to any fonts registered with the Beam SDK (at startup), options are: regular, bold, 
    semi_bold - default value is “bold”


* **custom_stateless_widget_header_text_color: Color -**

    Color that customizes the Impact widget’s stateless header text color


* **custom_stateless_widget_body_text_size: Integer -**

    Integer sets the “stateful” impact button’s text size, default value 16sp

* **custom_stateless_widget_body_font: String -**

    String sets the “stateful” impact button’s text font to any fonts registered with the Beam SDK (at startup), options are: regular, bold, 
    semi_bold - default value is “regular”

* **custom_stateless_widget_body_text_color: Color -**

    Color that customizes the Impact widget’s stateless body text color

* **custom_impact_dialog_header_bottom_border_color: Color -**

    Color that customizes the Impact widget’s dialog header bottom border line color

* **custom_impact_dialog_tab_all_caps: Boolean -**

    Boolean to enable capitalization of the Impact widget’s dialog tab headers