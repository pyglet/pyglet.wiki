# pyglet 2.0 #
Branch: *master*

This will be a big release. The core of pyglet has until now been based on the fixed function OpenGL pipeline. In this release, the internals have been upgraded to modern OpenGL. This includes support for custom Shaders, with pyglet containing it's own default Shaders. The API remains largely unchanged, with the exception of the `pyglet.graphics` module. If you are not using OpenGL directly in your app/game, then this new release should be nearly a drop in upgrade. If you *are* using OpenGL directly, then you will need to adapt those parts to modern OpenGL. 

* Drop python 2.x support, including removal of `future` module usage [**Done**]
* Add new `shader` module with Shader and ShaderProgram classes [**Done**]
* Upgrade `sprite` module for GL3 [**Done**]
* Upgrade `graphics` module for GL3 [**Done**]
* Fix `text.layout.ScrollableTextLayout` for GL3 [**Done**]
* Fix `text.layout.IncrementalTextLayout` for GL3 [**In Progress**]
* New GameController API, for automatic mapping and consistent internal layout [**Done**]

### Examples:

1. placeholder