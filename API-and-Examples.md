# dat.GUIVR
Namespace for the module. Has a few methods:

## .create( name )
Returns a GUI Object.
`const gui = dat.GUIVR.create( name );`
* name: what text will show up at the top of the gui tab

## .addInputObject( object3D )
Takes any object3D and returns an Input (laser pointer) for dat.GUIVR.
* object3D: any THREE.Object3D object (mesh, group, etc)

## .enableMouse() / .disableMouse()
Enables or disables mouse interaction.


# GUI Object
Each GUI is a self contained list of controllers that can be moved around and minimized.

## .add( object, property, arg3, arg4, ... )
Creates a new controller and returns it. See controllers and [controllers and how to create them](https://github.com/dataarts/dat.guiVR/wiki/Creating-Controllers).

Example:

`gui.add( object, 'numericProperty', min, max );`

This creates a slider that manipulates object.numericProperty.

## .addSlider( min, max )
Adds a stateless slider controller where the value is implicit. Equivalent to doing:

`gui.add( {x:0}, 'x', min, max );`

* min/max: numbers

## .addDropdown( options )
Adds a stateless dropdown controller. Equivalent to doing:

`gui.add( {option:''}, [options...] );`

* options: an array or object literal

## .addCheckbox( defaultOption )
Adds a stateless checkbox controller. Equivalent to doing:

`gui.add( {flag: false}, 'flag' );`

* defaultOption: boolean, sets the initial state

## .addSimpleButton( func )
Adds a stateless button controller. Equivalent to doing:

`gui.add( {f:function(){...}}, 'f' );

* func: any function that will be run when the button is pressed