## Mouse controls
* Orbit: hold left-click and drag
* Pan: hold right-click and drag (this changes the point around which you orbit)
* Zoom: scroll
* Focus: double click on an object (directly or in the __Scene__ list) to bring it closer and orbit around it

## Editing and removing objects
Clicking an object directly or in the __Scene__ list in the sidebar will put a bounding box around it and bring up its properties in the __Object__, __Geometry__, and __Material__ tabs below. Sometimes clicking directly won't work because several objects overlap, in which case you should use the __Scene__ list.

### Deletion
Selected objects can be removed with the delete key.

### Visible/invisible, position, rotation, and scale
These properties can be changed in the __Object__ tab. Position, scale, and rotation can also be changed directly using the red/green/blue arrows that show up when an object is selected, and the translate/rotate/scale menu at the bottom of the scene.

### Color and transparency
The __Material__ tab lets you change an object's color and opacity (the __Transparent__ checkbox needs to be checked for opacity changes to take effect).

### Groups
In the __Scene__ list, when objects show up as indented under a parent, that means they are part of a group. Moving or deleting the parent does the same for all children. To create an empty group, click __Group__ in the __Add__ menu. To add an object to a group, find its name in the __Scene__ list and drag it onto the group.

### Name and user data
In the __Object__ tab, you can change the __Name__ of an object to anything you want. You can save notes about an object in the __User data__ field with JSON syntax, like so:

```
{"Notes": "Some notes about the object"}
```

## Adding W7-X elements
All these operations are available under the __W7-X__ tab in the sidebar. For anything here to work, unless you're directly on the W7-X network, you need to be using the [FortiClient VPN](https://wikis.ipp-hgw.mpg.de/W7X/images/f/fe/W7-X_remote_access_Jan_2019.pdf).

### 3D models
Under the __Models__ tab, the category picker lets you add

* __Assemblies__ from componentsDB for W7-X structures made up of many individual components
* __Components__ from componentsDB including ones that are not part of assemblies
* __Coils__ from coilsDB stored as 3D lines with no thickness which vary based on the magnetic configuration
* __Plasma__ surfaces like the last closed flux surface or magnetic axis (coming soon)
* __Diagnostics__ which are not in the componentsDB (coming soon)

### Poincaré plot
In the __Magnetics__ tab, you can get a Poincaré plot at the specified toroidal angle using the __Add Poincaré__ button.

### Field lines
In the __Magnetics__ tab, using the same settings as the Poincaré plot, you can add magnetic field line traces using the __Add field lines__ button. A minimum of 2 starting points is required for reasons currently unknown.

### Flux surfaces
In the __Magnetics__ tab, flux surfaces can be placed at the specified toroidal angle using the __Add flux surfaces__ button.

## Adding lights
From the __Add__ menu, you can place a

* __Point light__, which casts light in all directions from its position
* __Global light__ defined by two colors for the upper/lower hemispheres of the scene 

These are added to the scene as normal objects with position represented by octahedra. A light's __Color__ can be changed in its __Object__ menu.

## Adding geometric elements
Circles, spheres, lines, etc. can be added from the __Add__ menu in the menubar.

## Adding preset camera views
If you want to view the scene from a number of preset positions, you can click __New Camera__ from the __Add__ menu and position it like any object. To see the scene from the new camera's point of view, select it from the __Camera__ dropdown in the top right corner of the scene.

## Rendering
Clicking __Render__ in the menubar will hide the grid, lights, and object axes/bounding boxes. Clicking __Edit Scene__ in the menubar will take you out of the render view.