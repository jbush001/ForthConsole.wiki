## Custom words
_color_ **cls** ( color -- ) \
Clears the screen to the passed color (0-15)

_color_ **setcolor** ( color -- ) \
Sets the color for subsequent drawing operations (0-15)

_x1_ _y1_ _x2_ _y2_ **draw_line** ( x1 y1 x2 y2 -- ) \
Draws a line between two points in the current color.

_x_ _y_ _w_ _h_ **draw_rect** ( x y w h ) \
Fills a rectangle w x h pixels at location x y with the current color.

_x_ _y_ _w_ _h_ _index_ **draw_sprite** ( x y w h index -- ) \
Draws the sprite pointed to by the given index at location X and Y. The sprite will be sized W x H 8x8 blocks.

_x_ _y_ _str_ **draw_text** ( x y str -- ) \
Draw a text string at the given location

**buttons** ( -- button ) \
Returns a bitmask of the currently held buttons

_frequency_ _duration_ **beep** ( freq dur -- ) \
Makes a sound with the given frequency and duration (in milliseconds)

----
## Standard Words

begin, char, until, while, repeat, do, loop, i, j, if, else, then, allot, variable, pick, random, move, erase, +!, case, of, endof, endcase, dup2, hex, decimal, binary, create, constant, +, -, *, /, mod, dup, or, and, xor, immediate, c@, c!, s", dsp@, rot, -rot, >r, r>, exit, branch, 0branch, !, @, ', &lt;comma&gt;, here, drop swap, over, base, state, :, ;, =, >, <, >=, <=, <>