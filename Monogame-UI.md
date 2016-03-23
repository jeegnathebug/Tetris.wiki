# Add a Monogame UI which will take care of the game loop, user input and drawing on the screen.

You will add a MonoGame Windows Project project to your solution. Within the game project, you will
build the classes similar to that shown on the next page. You will notice that the MonoGame classes
use the business classes extensively. The ShapeSprite class is responsible for rendering the active
shape, as well as collecting keyboard input. The BoardSprite is responsible for drawing the Board (the
pile is distinguished from the rest by its Colors). The ScoreSprite is responsible for writing score-related
information, such as the level, number of lines cleared, and the score. The Game1 class instantiates
the appropriate business classes and the sprites, and adds the sprites to its components list. It also
observes the Board class to know when the game is over: at that stage it will remove the ShapeSprite
from the components so that it is out of the game loop, and informs the ScoreSprite so that a message
is displayed.

I have provided you two block png: one to use for empty Board cells, and one for filled cells / Blocks.
Use the SpriteBatch.Draw overload to tint the filled blocks with the correct colour.
Note that the ShapeSprite is responsible for asking the current piece to move down. The frequency with
which this happens is based on the level:

`dropDelay = (11-level) * 0.05 seconds`

In other words, at level 1, the shape will drop at every ½ second, increasing at every level by 0.05
seconds, or 1/20 of a second. Since the maximum level is 10, the quickest that the shape will move
down is every 1/20 of a second. The game loop iterates at every 1/60 of a second, so you will need to
use a threshold in your Update method to throttle how often you ask the shape to move down.

Refer to the sequence diagrams below to understand how the classes interact with each other.

![](http://s10.postimg.org/qset4u18p/Screen_Hunter_157_Mar_23_11_24.gif)