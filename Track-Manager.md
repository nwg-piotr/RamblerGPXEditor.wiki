The **Track Manager** is a single, and quite simple activity, which allows to **browse**, **delete**, **import** and **export tracks**. It also offers a tool to **convert** simple or multiple **Tracks into Routes**, and add / move them to your Routes database. There's no Tracks view filtering for two reasons:

1. The GeoKarambola library doesn't offer a tracks view filter.
1. Although the above could be done, storing a large number of tracks on an Android device and managing them may be a problem. Usually each Track contains large amount (thousands) of track points, which would cost your phone or tablet a lot of space to store and memory / processor usage to display. Surely it could be done in the future, if it turns out useful to anyone.

The main screen offers an interface similar to the [[Routes Browser|Route-Manager#routes-browser]]:

![Track Manager](http://dev.nwg.pl/redit/track_manager.png)

1. Touch the Track **name label** or the **final point** (checkered flag) to select the Track. As selected, the path gets highlighted, and other tracks go grey semitransparent.
1. Touch the **Next** or **Previous** button to select Tracks in sequence.
1. Open the **Navigation Drawer** to comfortably select tracks from the list:

![Track Manager Drawer](http://dev.nwg.pl/redit/track_manager_drawer.png)

Touch the map anywhere to deselect currently selected Track. Touch the **Zoom to fit** button to scroll the map to the current selection boundaries (or to all tracks if nothing selected).

As soon as you select a Track, the **Edit Button** (pencil) gets active. Touch it to edit the **Track properties**.