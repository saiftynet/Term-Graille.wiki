Taking advantage to the pseudo-pixel graphics capability, there are several commands available and a Turtle/Logo Graphics scripting.

`$canvas->unset($x,$y)` Sets the pixel value at `$x,$y` to blank 

`$canvas->pixel($x,$y)`  Gets the pixel value at `$x,$y`

`$canvas->clear()`  Re-initialises the canvas with blank braille characters

`$canvas->line($x1,$y1,$x2,$y2,$value)` 
Uses Algorithm::Line::Bresenham to draw a line from `$x1,$y1` to `$x2,$y2`.
The optional value `$value` sets or unsets the pixels. If `$value` is a 
valid colour (see below) the line will be drawn with that colour.


`$canvas->circle($x1,$y1,$radius,$value)`  
Uses Algorithm::Line::Bresenham to draw a circle centered at `$x1,$y1`
with radius `$radius` to `$x2,$y2`.
The optional value `$value` sets or unsets the pixels. If `$value` is a 
valid colour (see below) the line will be drawn with that colour.

`$canvas->ellipse_rect($x1,$y1,$x2,$y2,$value)`    
Uses Algorithm::Line::Bresenham to draw a rectangular ellipse,  (an 
ellipse bounded by a rectangle defined by `$x1,$y1,$x2,$y2`).
The optional value C<$value> sets or unsets the pixels. If `$value` is a 
valid colour (see below) the line will be drawn with that colour.

`$canvas->quad_bezier($x1,$y1,$x2,$y2,$x3,$y3,$value)`    
Uses Algorithm::Line::Bresenham to draw a quadratic bezier, defined by
end points `$x1,$y1,$x3,$y3`) and control point `$x2,$y2`.
The optional value C<$value> sets or unsets the pixels. If C<$value> is a 
valid colour (see below) the line will be drawn with that colour.

`$canvas->thick_line($x1,$y1,$x2,$y2,$thickness,$value)`    
Uses Algorithm::Line::Bresenham to draw a thick line, defined by
end points `$x1,$y1,$x2,$y2`) and thickness `$thickness`.
The optional value `$value` sets or unsets the pixels. If `$value` is a 
valid colour (see below) the line will be drawn with that colour.

`$canvas->varthick_line($x0,$y0,  $x1,$y1, $left,$argL, $right,$argR, $value);`  Uses Algorithm::Line::Bresenham to draw a variable thickness, defined by
end points `$x0,$y0,$x1,$y1`) and thickness defined by two user defined functions, each function taking as arguments `arg<L|R>, $pos, $len`
and returning thickness of the left and right sides
of the line. The optional value C<$value> sets or unsets the pixels.
If C<$value> is a valid colour (see below) the line will be drawn with that colour.

`$canvas->polyline($x1,$y1,....,$xn,$yn,$value)`   Uses Algorithm::Line::Bresenham to draw a poly line, form a sequences of points. The optional value `$value` sets or unsets the pixels. If `$value` is a valid colour (see below) the line will be drawn with that colour.

`$canvas->scroll($direction,$wrap)`    
Scrolls in `$direction`.  $direction may be
"l", "left", "r","right", "u","up","d", "down". 
Beacuse of the use of Braille characters, up/down scrolling is 4 pixels 
at a time, whereas left right scrolling is 2 pixels at a time. If 
C<$wrap> is a true value, the screen wraps around.

`$canvas<blockBlit($block,$gridX, $gridY)>` Allows blitting a 2d arrays to a grid location in the canvas.  Useful for 
printing using a Graille font.

`$canvas->exportCanvas($filename)` , `$canvas->importCanvas($filename,[$toBuffer])`
This allows the loading and unloading of a canvas from a file.  There is
no checking of the dimension of the canvas being imported at the moment.
Import can be direct to the canvas, the function return the loaded data
as an ArrayRef, the optional `$toBuffer` parameter, if true prevents 
loading the data onto the canvas.
