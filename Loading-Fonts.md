dat.GUIVR uses [SDF Text Rendering](https://www.mapbox.com/blog/text-signed-distance-fields/) in order to get crisp text in WebGL. Because of this, no DOM fonts or layout is allowed on the GUI. This requires GUIVR to load two additional files in your project.

By default, GUIVR looks for lucidasansunicode.png and lucidasansunicode.fnt in your project/fonts folder. You can [download these from the example](https://github.com/dataarts/dat.guiVR/tree/master/examples/fonts).

In your project folder, have a `fonts/` folder include the two font files:
- [lucidasansunicode.fnt](https://raw.githubusercontent.com/dataarts/dat.guiVR/master/examples/fonts/lucidasansunicode.fnt?token=AA_j0J1t-k5GXZsOcJBIoOOg9feXDNlpks5X4yojwA%3D%3D)
- [lucidasansunicode.png](https://github.com/dataarts/dat.guiVR/raw/master/examples/fonts/lucidasansunicode.png)


So that it looks like

- `/yourproject/fonts/lucidasansunicode.fnt`
- `/yourproject/fonts/lucidasansunicode.png`

## Custom Fonts Folder

You can also change the location of these font files by telling GUIVR where they are:


    const gui = DATGUIVR({
      fontPath: 'your/font/path',
      fontName: 'yourFontName'
    });

GUIVR Expects a .png and .fnt file to be located as `your/font/path/yourFontName.png/fnt`.

## Generating your own fonts

Our font was generated using [Hiero via libgdx](https://github.com/libgdx/libgdx/wiki/Hiero). You can use that utility to generate your own fonts to replace the default one.

