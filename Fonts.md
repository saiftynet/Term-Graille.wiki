Fonts are an extension to Term::Graille and allow the use of arbitrary fonts stored as Graille Fonts (typically with a .grf extension.
In order to facilitate this a number of 8-bit fonts have been transformed.  `Term::Graille::Fonts` exports a number of functions that can be used to put text onto the `$canvas`.  Multiple fonts are loadable.

```
#!/usr/env perl

use Term::Graille;
use Term::Graille::Font  qw/convertDG saveGrf loadGrf fontWrite/;

my $canvas=new Term::Graille(width=>100,height=>40,top=>4,left=>10,);

my $font=loadGrf("./fonts/Everest.grf");  # the font is loaded as a hash mapping printable character to an array of Braille Characters ;
my $text="Hello World!";

for (0..length $text){
 fontWrite($canvas,$font,$_*4,20,substr($text,$_,1) )
}

```
![image](https://user-images.githubusercontent.com/34284663/206566241-2d1df946-2e18-43b2-9332-4ec6f71eeee3.png)


* `my $grf=convertDG("$fontName.z80.asm");` Reads an ASM file as on [Damien Guard's typography pages](https://damieng.com/typography/zx-origins) and returns a hashref
containing the extracted 8x8 fonts converted into 4x2 Braille characters.


* `saveGrf($font,$file)` Uses Data::Dumper to produce convert a font hashref into a file that can
be read using loadGrf

* `my $font=loadGrf($file)` Loads a font hashref from a file.  The hashRef indexes 4x2 braille character
blocks by character they represent;  This may be used to represent any kind of character block, including tilemaps, sprites etc.

* `$fontWrite($canvas,$font,$gridX,$gridY,$char)` Writes a `$char` using a loaded font into a particular grid
location in a `$canvas`;


![fonts](https://user-images.githubusercontent.com/34284663/179078012-69f9f535-8d41-46b0-ba68-0a5dbe613cd9.gif)


