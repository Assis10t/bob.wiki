Version 1.0

This is a list of requirements for the minimum viable product. For additional requirements see [here](Additional-Features)

## Definitions
_drop off point_ the area where the user collects the item from

## Robot

There are several systems that need to work together on the robot.

### Motion

The robot must be able to move from the drop off point to a set position in the storage unit.

### Item Retrieval

The robot must be able to reliably remove an item from a shelf and carry it to the drop off point.

The robot must be able to traverse a shelf vertically in order to reach items on higher shelves.

### Location Awareness

The robot should be able to identify when it is at a certain location.

## User Interaction
**Android**
* For users to browse & order items. 
* Authentication
* QR code to show to the store employee, which lets them pick up the item they ordered.
* Common style guide with the website. (Harry)
* *Optional* Transition animations to make it look nicer.
* *Optional* Recipes
* *Optional* Payments
* **Technologies:** Android Studio, Kotlin.

**Website**
* For merchants to add items to their warehouse/shop.
* Interface 
* Homepage for guests to know about BOB and link to install the Play Store app.
* Information for investors/merchants.
* Common style guide with the App.
* *Optional* Animations and cosmetics to make website look fancy.
* *Optional* Users to browse items and order.
* **Technologies:** Vue.js, Javascript ES6, Sass, Webpack, Babel.

**Firebase Database**
* Contains all item/order information.
* Source of information for the Android app, Website and backend.
* Users can view items, and can add/view orders.
* Merchants can add/remove/view items, and can view orders.
* User authentication functionality.
* Database rules for security.
* Initially warehouse layout information is hardcoded.
* *Optional* Merchants can change warehouse layout through website.
* *Optional* Users can cancel orders.

**Backend**
* Gets notified about new orders.
* Reads warehouse layout information from Firebase.
* Navigates the robot to pick up items.
* Updates order status information.
* **Technologies:** Node.js.