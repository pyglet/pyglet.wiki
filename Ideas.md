This page lists things that would be nice to work on, but are not considered critical. If you want to get involved with pyglet, you can use this list for ideas. You should also read the [contribute](Contribute) page for further information. 


**Improve the documentation.**

The documentation can always use improvements, and is a good place to start for new contributors.

**Allow passing loaded Font instance to text objects.**

Currently all text objects require you to supply the name of the font. However if you have loaded a custom font, it seems more logical to be able to pass the font object instead.

**Enhance the ImageGrid & TextureGrid to allow setting image anchors**

Currently, you must manually iterate over all of the resultant image slices and set their anchors. An idea would be to allow passing these x/y anchor values into the ImageGrid on creation.

**Add support for Animated mouse cursors**

The `pyglet.window.ImageMouseCursor` exists for setting a custom image as a cursor. A similar `AnimatedMouseCursor` could be created allowing animated cursors.