## Screen operations

Once a canvas has been [created](https://github.com/saiftynet/Term-Graille/wiki/The-Canvas) several things can be done to manipulate the whole screen.


* `$canvas->clear()` clears the canvas.  This is different from `clearscreen()` which is exported by Term::Graille and clears the whole screen.

* `$canvas->scroll($direction,$wrap, $noChars)` scrolls the screen ($direction =~/^[lrud]$/,$wrap (true|false),$noChars is number of characters to scroll; left right scrolls are 2 pixels at a time, vertical scrolls are 4 pixels at a time.

* `$canvas->exportCanvas($file)` exports current canvas to a file

* `$canvas->importCanvas($file,$toBuffer)` imports a canvas from a file, either directly to the screen, or if specified to a buffer.