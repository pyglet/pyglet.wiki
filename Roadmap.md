# pyglet 1.3 #
Branch: *pyglet-1.3-maintenance*

Focus is on quality and Python 3.

* Increase test coverage [**Done**]
* Convert test code to be compatible with both Py2 and Py3 without 2to3 [**Done**]
* Convert pyglet to be compatible with both Py2 and Py3 without 2to3 [**Done**]
* Refactor pyglet.media [**Done**]
* Integrate new heap-clock (https://bitbucket.org/leif_theden/pyglet/branch/heap_clock) [**Done**] 

# pyglet 1.3.x #
Branch: *pyglet-1.3-maintenance*

* Maintenance versions for backwards compatibility

# pyglet 1.4 #
Branch: *default*

This release will add external FFMpeg support for playing back compressed audio and video formats. This replaces AVbin, which is currently unmaintained. FFMpeg support is still experimental, but should be usable.  The 1.4 branch will be the last one supporting legacy OpenGL (2.0), and Python 2. 

* Remove Carbon support [**Done**]
* Merge Dan Gillet's FFMpeg work (https://bitbucket.org/dangillet/pyglet/branch/ffmpeg) [**Done**] 
* Revise minimum supported platform versions

# pyglet 2.0 (or 3k) #
Branch: *default*

This is a big release. The core of pyglet has until now been based on the fixed function OpenGL pipeline. In this release, the internals have been upgrade to use modern OpenGL. This includes support for custom Shaders, with pyglet containing it's own default Shaders. The API remains largely unchanged, with only minor differences to the `pyglet.graphics` module. If you are not using OpenGL directly in your app/game, then this new release should be a drop in upgrade. If you *are* using OpenGL directly, then you will need to adapt those parts to modern OpenGL. 

* Drop python 2.x support, including removal of `future` module usage [**In progress**]
* Add new `shader` module with Shader and ShaderProgram classes [**Done**]
* Upgrade `sprite` module for GL3 [**Done**]
* Upgrade `graphics` module for GL3 [**Done**]
* Fix `text.layout.ScrollableTextLayout` for GL3
* Fix `text.layout.IncrementalTextLayout` for GL3

# future #
Branch: *default*

Some additional features that will appear in a future release.

* Refactor event handling [**In progress**]
* New GameController API, for automatic mapping and consistent internal layout [**In progress**]
* Migrate to IDirectSound8. This only breaks support for Windows9x and older;
* Add DirectWrite support for fonts as an alternative to GDI+.