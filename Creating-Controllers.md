To add controllers, first you must have a group to add it to.

# Create a new folder
    const folder = dat.GUIVR.create( 'settings' );
    scene.add( folder );

# Sliders
    folder.add( object, 'numericProperty', min, max );

Sliders have a step function which forces the value to be within the specified increment.

    folder.add( object, 'property', min, max ).step( 0.1 );

# Checkboxes
    folder.add( state, 'boolProperty' );

If `state.boolProperty = true` or `false` then the controller will become a checkbox.

# Dropdowns
    folder.add( state, 'anyProperty', arrayOrObject );

If the third argument is an array or object, the controller will become a dropdown with those options.

# Buttons
    folder.add( state, 'functionProperty' );

If `state.functionProperty` is a function then the controller will become a button and the function will run whenever you press it.