# Routes Browser  

Routes Browser is the main screen you see after touching the **Route Manager** button. You can browse and select routes here, and also launch other route-related activities.

As you first touch the **Zoom to fit** button, you may see a mess: many routes drawn one over another, or tiny, barely visible lines scattered around the world. In other words - graphical representation of your Routes database may be difficult to read at first sight:

![Main screen](http://dev.nwg.pl/redit/routes_browser.png)

The application offers a couple of ways to navigate among your routes:

1. Touch the route **name label** or the **final point** (checkered flag) to select a route. As selected, the path gets highlighted, and other routes go grey semitransparent.
1. Touch the **Next** or **Previous** button to select Routes in sequence.
1. Open the **Navigation Drawer** to comfortably select routes from the list.

![Main screen](http://dev.nwg.pl/redit/routes_browser_drawer.png)

Touch the map anywhere to deselect currently selected route. Touch the **Zoom to fit** button to scroll the map to the current selection boundaries (or to all routes if nothing selected).

The bottom menu bar buttons:

- **Filter button:** launches the view filtering dialog.
- **|< Previous button:** selects the previous route.
- **[ ] Zoom to fit button:** zooms the map to fit all the POI visible at current filtering settings.
- **>| Next button:** selects the next route.
- **Pencil button:** opens currently selected Route in the [[Route Editor|Route-Editor]].

Touch the **Filter button** to enter the **Routes view filter** dialog:

![Main screen](http://dev.nwg.pl/redit/routes_browser_filter.png)

- **Filter by Types:** filters view to show Routes of certain type(s).
- **Filter by Length:** filters view to show Routes in specified length range.
- **Distance to route:** filters view to show Routes which nearest point there is in a specified distance range.

# Routes Browser Menu

The Browser menu launches other activities, and provides I/O to import and export routes. The menu entries greyed out in the picture below apply to the currently selected route. 

![Routes Browser Menu](http://dev.nwg.pl/redit/routes_browser_menu.png)

- **Draw manually** runs empty [[Route Editor|Route-Editor]] to draw a route manually point-by-point.
- **Draw automatically** launches the **Route Creator** activity.
- **Edit selected** opens the Route properties dialog for currently selected Route.
- **Optimize selected** opens currently selected Route in the **Route Optimizer**.
- **Delete selected** deletes currently selected route.
- **Clear all routes** deletes all routes from memory, regardless of the current view filtering.
- **Import routes** imports to memory selected routes from an external GPX file.
- **Import tracks** imports to memory selected tracks from an external GPX file, and converts them into routes.
- **Export** allows to add selected routes from memory to an external GPX file.
- **Show POI** checkbox determines if the POI layer should be drawn over the routes.

Although the **Track Manager** includes a handful of track-related tools, the **Import tracks** feature of the **Routes Browser** named above is worth of mention. If - for example - you've just recorded a workout with a GPX tracking application or device, you can save it to a file, copy to your Android device and import directly as a Route.

![Importing Tracks](http://dev.nwg.pl/redit/routes_browser_import_tracks.png)

You can either import raw Track and later open it in the **Route Optimizer**, or check the **Optimize** check box, enter **Max Route Points number** and a desired **Max Error** [m] value, to have the route optimized during conversion from the track format.