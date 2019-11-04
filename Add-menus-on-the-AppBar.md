### Add the menus on the `AppBar` as described in the specifications

This step can be followed up on the [Menu Tests](https://github.com/citrone/menu-tests) project (which is also part of the preparation for Chuck Norris Jokes project).

In this page you will only find things that didn't work as expected or differences.

#### Differences
It turned out that there were some things to be careful of.

##### Create the `AppBar` menu items
I have created a `main_menu.xml` (besides the already existing `bottom_nav_menu.xml`) to handle the `AppBar` menu. Inside I placed both options for `Settings` and `Categories`, the last one being hidden. The menu is inflated in MainActivity and would contain both options, but see next point.

##### Hide the `Categories` menu when on `All` fragment
In `onCreateOptionsMenu` function, after inflating the menu, hide the `Categories` option:
```kotlin
override fun onCreateOptionsMenu(menu: Menu?): Boolean {
    menuInflater.inflate(R.menu.main_menu, menu)
    menu?.findItem(R.id.main_menu_categories)?.setVisible(false)
    return true
}
```

##### Hide the `Categories` menu when on `Categories` fragment