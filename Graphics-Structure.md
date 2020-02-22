The display is a series of [planes.Planes](https://github.com/rcriii42/mPyre/blob/master/src/planes/__init__.py) objects, that subclass [pygame.Surface](https://www.pygame.org/docs/ref/surface.html):

> ``GameWindow.screen ``
> ``(planes.Display)``
>     ``|``
>     ``+-----------------------------------+----------------------+``
>     ``|                                   |                      |``
> ``scroller                      GameWindow.turn_status     GameWindow.player_status``
> ``(planes.gui.ScrollingPlane)   (planes.gui.Button)        (planes.gui.Button)``
>     ``|``
>     ``|``
> ``GameWindow.game_plane``
> ``(planes.Plane)``
>     ``|``
>     ``+----------------+``
>     ``|                |``
> ``City.plane        Unit.plane``
> ``(planes.Plane)    (planes.Plane)``


