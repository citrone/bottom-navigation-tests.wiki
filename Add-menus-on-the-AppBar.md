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

##### Show the `Categories` menu when on `Categories` fragment
* override the `onCreateOptionsMenu` function in the fragment and set the option to visible
```kotlin
override fun onCreateOptionsMenu(menu: Menu, inflater: MenuInflater) {
    menu.findItem(R.id.main_menu_categories).setVisible(true)
}
```
* in order the `onCreateOptionsMenu` to work in a fragment, in `onCreateView` one must tell the system that the fragment has options menu:
```kotlin
...
val binding: FragmentDashboardBinding = DataBindingUtil.inflate(
            inflater, R.layout.fragment_dashboard, container, false)
        binding.dashboardViewModel = dashboardViewModel

        setHasOptionsMenu(true)
...
        return binding.root
```

The rest of the code is like in the Menu Tests project