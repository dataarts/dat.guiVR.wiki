Folders in GUIVR are similar to [folders in regular dat gui](https://workshop.chromeexperiments.com/examples/gui/#3--Folders). You create one and you can attach any number of controllers to them.

In GUIVR, folders are Object3Ds that should be added to the scene

      const folder = gui.addFolder( 'folder settings' );
      scene.add( folder );

You can still position, scale, and rotate these folders.

Next, you can add controllers to them:

      controller = gui.add( state, 'radius', 1, 20 );
      folder.add( controller )

The folder.add function can take any number of controllers, so you can do

      folder.add( controller1, controller2, controller3, controller4, etc );

For the time being you can't nest folders.