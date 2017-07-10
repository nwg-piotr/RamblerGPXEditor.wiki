The **Route Editor** activity performs a dual role: 
1. Select **Draw manually** in the [[Routes Browser menu|Route-Manager#routes-browser-menu]] to open the Route Editor, and draw a new route manually, point-by-point.
1. Select a Route in the [[Routes Browser|Route-Manager#routes-browser]], and press the **Pencil button** to edit points of the currently selected Route.

![Route Editor](http://dev.nwg.pl/redit/route_editor.png)

Pay attention that a limited to [`POINTS_DISPLAY_LIMIT`](https://github.com/nwg-piotr/RamblerGPXEditor/blob/master/Application/src/main/java/pl/nwg/dev/rambler/gpx/Data.java#L84), nearest to the center of the map number of route points is being drawn at a time, in order to limit the memory usage. Scroll / zoom the map in to select the area you want to edit.

The markers number limitation applies to POI, too. If you turn the POI layer on, just the markers in the current [map bounding box](https://github.com/nwg-piotr/RamblerGPXEditor/blob/master/Application/src/main/java/pl/nwg/dev/rambler/gpx/RouteEditorActivity.java#L348) will be drawn. As you scroll the map, the view should refresh on the [`MotionEvent.ACTION_UP`](https://github.com/nwg-piotr/RamblerGPXEditor/blob/master/Application/src/main/java/pl/nwg/dev/rambler/gpx/RouteEditorActivity.java#L959) event. Tap the map again if it happens not to.

**Route point actions:**

- **Long press** the map to add a new route point.
- **Drag** a marker to change the route point position.
- **Touch a route point** marker to display the **Route Point edition** dialog:

![Route Point Dialog](http://dev.nwg.pl/redit/route_editor_point_dialog.png)

- **Enter name** if you want the Route Point to have one.
- **Start/End** button breaks the Route in the selected point, and reorders points to establish Start and Finish here. **This only makes sense if the route is a loop**, and you want it to **start from another place** than it was drawn originally.
- **End here** button deletes all route points after the selected one.
- **Insert B4** button **inserts** a new route point **before** the selected one, halfway to the previous one.
- **Delete** button deletes the currently selected route point.
- **Apply** button saves the Route Point name you entered in the **Enter name** field.

If you turn the **Show POI** menu checkbox on, you can touch a POI marker to add its location as a Route Point:

![Add from POI](http://dev.nwg.pl/redit/route_editor_poi2point.png)

- Touch the **Append** button do add the POI position as the last Route Point.
- Touch the **Insert** button to insert the POI location into the nearest Route segment.

**Route Editor Menu**, besides the **Show POI** checkbox, contains also the **Revert route** entry. It reverts order of route points, and the route Start becomes its Finish.

![Route Editor Menu](http://dev.nwg.pl/redit/route_editor_menu.png)