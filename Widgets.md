Widgets require special care and setup to work as intended when using the Child theme.   

Below is a list of instructions to ensure the proper function and display of widgets.   

To begin with, the Child theme allows for widgets to be placed into 2 distinct widget areas: the standard **Main Sidebar** area and the **Below Content Widget Area**.

![Widget Area](https://snag.gy/FAQ6pE.jpg)

Widgets in the **Main Sidebar** are available for use on all Child templates; and as the instructions in the WP Admin area note (as seen in the screenshot above), to use widgets in the **Below Content Widget Area**, either the **Front Page** or **Widgetized Page** templates must be selected.

Further, each widget placed can be selected to appear - or not - on selected pages or posts, like so:

![Widget Context](https://snag.gy/xw9tLS.jpg)


***

### Adding **css classes** to widgets

In addition to controlling the context - or placement - of a widget, we can also control other - display - features, as well, by adding specific classes to each widget, like so:

![Widget Classes](https://snag.gy/oqRd2S.jpg)

As seen in the screenshot above, classes should be added without commas. There are 6 classes that are available for use with widgets (3 of which will be discussed here, the remainder in the following sections): `callout`; `hide-title`; and `no-top-border` (although, it is doubtful that these would ever all be used together).

The `callout` class is used for the following effect:

![Callout Widget](https://snag.gy/dRLrfM.jpg)

The `hide-title` and `no-top-border` classes, usually used together, are typically added to widgets that hold buttons (the `no-top-border` class would be added, as seen in the screenshot below, if the button widget was the topmost widget in the sidebar):

![Button Widget](https://snag.gy/mBOfio.jpg)

By way of explanation, each widget is given a name - a title - in the WP Admin area, but in cases - like the button - where the name of the widget is not intended to be seen by the site visitor, the `hide-title` class should be added.

As far as adding buttons to widgets goes, the following syntax should be used (inside a **Text Widget**):

![Widget Button HTML](https://snag.gy/Bok6JO.jpg)  

***

### Adding **social media icons** to widgets

![Social Media Widget](https://snag.gy/p3ymFN.jpg)

Social media icons can be added to widgets using the syntax seen in the screenshot below (inside a **Text Widget**):

![Adding Social Media to Widgets](https://snag.gy/FDd3lM.jpg)

In addition, in order for social media icons to appear properly, a 4th css class is available must be added, as well: `connect-widget`.

There are currently 7 social media icons available for use with widgets, and they can be added using the following classes (to each individual `span` element as seen in the screenshot above): `twitter-connect`, `fb-connect`, `email-connect`, `instagram-connect`, `youtube-connect`, `pinterest-connect` and `google-plus-connect`.

While our links (and social media icons) are usually styled blue #338bc5, we have created a separate css class of `connect-alt` to achieve the following look if need be:

![AKDC Social Media Widget](https://snag.gy/R91Wjt.jpg)

The syntax in the widget itself must also be changed as seen here:

![AKDC Social Widget Syntax](https://snag.gy/FIPLHo.jpg)


***


### The staff widget

Information about staff can be created like in the screenshot below by adding the syntax seen in the 2nd screenshot, as well as adding a css class of `staff-widget` (inside a **Text Widget**).

![Staff Widget](https://snag.gy/8OFm2g.jpg)

![Staff Widget Syntax](https://snag.gy/n3QU5q.jpg)


***

### Controlling where widgets appear

Typically, once a widget is added to a site's sidebar, it appears everywhere: on every page and post (provided the page template allows for it).

Obviously, this is suboptimal. Ideally, each widget's placement could easily be controlled so that it would only appear on the page and in the position of your choosing, without resorting to CSS trickery.

For this purpose, we have 2 plugins to do the job (1 of which will eventually be removed and whose contents and settings will be transferred to the other).

Currently, the 5 established Child sites mentioned on the first page of this wiki all use the **Widget Context** plugin. Eventually, these 5 sites will migrate to the **Display Widget** plugin, which the newer sites already use.

To illustrate how to use each plugin to accomplish the same goal (and why we favour one over the other), let's try and place the widget in the screenshot below on 3 specific pages:

![Example Widget](https://snag.gy/7U6Xmc.jpg)

### Widget Context plugin

![Widget Context Plugin](https://snag.gy/TiegtA.jpg)

![Dropdown Extended WC Plugin](https://snag.gy/3lNbyA.jpg)

### Display Widget plugin

![Display Widget Plugin](https://snag.gy/B6IWvA.jpg)

![Dropdown Extended DW Plugin](https://snag.gy/p5bv4C.jpg)



***


### The Ultimate Posts Widget


[Go to Ultimate Posts Widget](/MITLibraries/MITLibraries-child/wiki/Ultimate-Posts-Widget-Plugin)