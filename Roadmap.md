# pyglet 1.4 #
Branch: *default*

This release adds external FFMpeg support for playing back compressed audio and video formats. This replaces AVbin, which is currently unmaintained. FFMpeg support is still experimental, but should be usable.  The 1.4 branch will be the last one supporting legacy OpenGL (2.0), and Python 2. 

* Remove Carbon support [**Done**]
* Merge Dan Gillet's FFMpeg work (https://bitbucket.org/dangillet/pyglet/branch/ffmpeg) [**Done**] 
* Revise minimum supported platform versions [**Done**]

# pyglet 2.0 #
Branch: *shaders*

This is a big release. The core of pyglet has until now been based on the fixed function OpenGL pipeline. In this release, the internals have been upgraded to modern OpenGL. This includes support for custom Shaders, with pyglet containing it's own default Shaders. The API remains largely unchanged, with only minor changes to the `pyglet.graphics` module. If you are not using OpenGL directly in your app/game, then this new release should be a drop in upgrade. If you *are* using OpenGL directly, then you will need to adapt those parts to modern OpenGL. 

* Drop python 2.x support, including removal of `future` module usage [**Done**]
* Add new `shader` module with Shader and ShaderProgram classes [**Done**]
* Upgrade `sprite` module for GL3 [**Done**]
* Upgrade `graphics` module for GL3 [**Done**]
* Fix `text.layout.ScrollableTextLayout` for GL3 [**Done**]
* Fix `text.layout.IncrementalTextLayout` for GL3 [**In Progress**]
* New GameController API, for automatic mapping and consistent internal layout [**Done**]


# future #
Branch: *default*

Some additional features that will appear in a future release.

* Refactor event handling
* Migrate to IDirectSound8. This only breaks support for Windows9x and older
* Add DirectWrite support for fonts as an alternative to GDI+