The **Route Creator** activity allows to define cardinal way points (such as Start, Intermediate point(s) if necessary and Finish), and then ask a routing server for series of coordinates, to have a route drawn automatically. The @osmdroid library uses its `RoadManager` to obtain a polyline representing subsequent coordinates, and it works very well. However, this app implements its own [Open Source Routing Machine](http://project-osrm.org/) Demo Server requests, and makes use of the [GeoKarambola](https://sourceforge.net/projects/geokarambola) library: received coordinates, parsed into a `Route()`, are being optimized afterwards with the `GpxUtils.simplifyRoute(final int maxSegments, final double accuracyMtr)` method. This way the resulting Route consists of as many route points as necessary.

**Please note, that the Route Creator is a bonus feature, and there are no guarantees regarding availability, stability or correctness of results.** Furthermore, the **Routing Type Button** (car / bicycle / pedestrian) works with the [[MapQuest|Route-Creator#mapquest]] routing only. [[Read more about routing servers|Route-Creator#routing-server]].

In the [[Routes Browser Menu|Route-Manager#routes-browser-menu]] select the **Draw automatically** entry to open the **Route Creator**. Long press the map to add way points. The straight line between them will be drawn.

If you turn on the POI layer (use menu to do so), you can add your POI locations as the way points, in the same way as you did in the [[Route Editor|Route-Editor]].

![Entering Way Points](http://dev.nwg.pl/redit/route_creator_waypoints.png)

Use the **Create Route Button** (below the **My Location Button**) to send routing request to the [[routing server|Route-Creator#routing-server]]. As soon as received, the resulting route will be drawn:

![Received Route](http://dev.nwg.pl/redit/route_creator_route.png)

You can still add, move or delete way points. Press the **Create Route button** again to redraw the route. Use the **Save Button** in the bottom bar when ready. This will open the **Route Properties Dialog**:

![Route Properties Dialog](http://dev.nwg.pl/redit/route_creator_properties.png)

The final way point way point location name will appear in the **Name** field. The **Type** field will be filled with the 'OSRM' value. The **Description** field will stay empty. Edit each value if necessary. Press the **Apply** button to add the newly created Route to the database. Use the **Edit points** button to add the route to the database, and open it in the [[Route Editor|Route-Editor]].

In the **Route Creator Menu**, apart from the **Show POI** checkbox, you'll also find entries to clear all the way points you entered, and to open the **Routing server** selection dialog. Read more on the latter below.

![Route Creator Menu](http://dev.nwg.pl/redit/route_creator_menu2.png)

## Routing Server

Open the **Route Creator Menu**, select the **Routing server** entry to select the routing provider. OSRM is selected by default.

![Choosing a routing server](http://dev.nwg.pl/redit/route_creator_server.png)

### OSRM

Uses the [Open Source Routing Machine](http://project-osrm.org) Demo server. Does not support routing types. Read more about [limitations](https://github.com/Project-OSRM/osrm-backend/wiki/Demo-server) and the [API Usage Policy](https://github.com/Project-OSRM/osrm-backend/wiki/Api-usage-policy).

### MapQuest

Uses the [MapQuest Directions API](https://developer.mapquest.com/documentation/directions-api) and the Free plan with 15,000 transactions per month limitation. It means, that the **routing may stop working when the monthly requests limit exceeded**. By using this feature, you agree on the MapQuest [Terms of use](http://hello.mapquest.com/terms-of-use).