GUIs in GUIVR are similar to [folders in regular dat gui](https://workshop.chromeexperiments.com/examples/gui/#3--Folders). You create one and you can attach any number of controllers to them.

In GUIVR, GUIs are Object3Ds that should be added to the scene

      const gui = dat.GUIVR.create( 'settings' );
      scene.add( gui );

You can still position, scale, and rotate these folders.

Next, you can add controllers to them:

      controller = gui.add( state, 'radius', 1, 20 );

The returned controller is a THREE.js object, so you can re-position or add them elsewhere on your scene.

To add an existing controller to a GUI (any number of them), you do

      gui.addController( controller1, controller2, controller3, controller4, etc );

For the time being you can't nest GUIs like folders.