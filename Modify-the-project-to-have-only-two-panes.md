### Have only two panes

The project should be modified to get rid of one pane and display only two. Also the icons should be changed to reflect the appropriately what our app will do.

#### Remove the extra fragment and it's associated data
* start by removing the `java/com.example.bottomnavigationtests/ui/notifications` folder
* remove the `res/layout/fragment_notifications.xml` layout file
* in the `res/navigation/mobile_navigation.xml` remove the reference to the notifications fragment
* in the `res/menu/bottom_nav_menu.xml` remove the notifications item
* in the `MainActivity.kt` remove the references to the notifications menu or fragment.

Run the app and check that there are no compilation errors and only two panes exist in the bottom nav.

