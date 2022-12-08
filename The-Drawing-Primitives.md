Taking advantage to the pseudo-pixel graphics capability, there are several commands available and a Turtle/Logo Graphics scripting.


sub set{
	use integer;
    push @_, 1 if @_ == 3;
	my ($self,$x,$y,$value)=@_;
	#exit if out of bounds
	return unless(($x<$self->{width})&&($x>=0)&&($y<$self->{height})&&($y>=0));
	#convert coordinates to character / pixel offset position
	my ($chrX,$chrY,$xOffset,$yOffset)=$self->charOffset($x,$y);
	
	my $bChr=chop($self->{grid}->[$chrY]->[$chrX]);
	if ($value=~/^[a-z]/){$self->{grid}->[$chrY]->[$chrX]=colour($value);}
	elsif ($value=~/^\033\[/){$self->{grid}->[$chrY]->[$chrX]=$value;}
	# ensure character is a braille character to start with
	$bChr='⠀' if (ord($bChr)&0x2800 !=0x2800); 

	$self->{grid}->[$chrY]->[$chrX].=$value?         # if $value is false, unset, or else set pixel
	   (chr( ord($self->{setPix}  -> [$xOffset]->[$yOffset]) | ord($bChr) ) ):
	   (chr( ord($self->{unsetPix}-> [$xOffset]->[$yOffset]) & ord($bChr)));	
}

=head3 C<$canvas-E<gt>unset($x,$y)>  
Sets the pixel value at C<$x,$y> to blank 
=cut
sub unset{
	my ($self,$x,$y)=@_;
	$self->set($x,$y,0);
}

sub charOffset{  # gets the character grid position and offset within that character
	             # give the pixel position
	use integer;
	my ($self,$x,$y)=@_;	
	return -1 unless(($x<$self->{width})&&($x>=0)&&($y<$self->{height})&&($y>=0));
	my $chrX=$x/2;my $xOffset=$x- $chrX*2; 
	my $chrY=$y/4;my $yOffset=$y- $chrY*4;
	return ($chrX,$chrY,$xOffset,$yOffset);
	
}

=head3 C<$canvas-E<gt>pixel($x,$y)>  
Gets the pixel value at C<$x,$y>
=cut
sub pixel{ #get pixel value at coordinates
	my ($self,$x,$y,$value)=@_;
	
	#exit if out of bounds
	return unless(($x<($self->{width}-1))&&($x>=0)&&($y<($self->{height}-1))&&($x>=0));
	
	#convert coordinates to character / pixel offset position
	my $chrX=$x/2;my $xOffset=$x- $chrX*2; 
	my $chrY=$y/4;my $yOffset=$y- $chrY*4;
	my $orOp=ord($self->{setPix}-> [$xOffset]->[$yOffset]) & ord($self->{grid}->[$chrY]->[$chrX]);
	return $orOp == ord('⠀')?0:1;
}

=head3 C<$canvas-E<gt>clear()>  
Re-initialises the canvas with blank braille characters
=cut
sub clear{
	my ($self,$x1,$y1,$x2,$y2)=@_;
    if(@_<2){
		$self->{grid}=[map {[( '⠀')x ($self->{width}/2+($self->{width}%2?1:0))]}(0..($self->{height}/4+($self->{height}%4?1:0)))]
	}
	else{
		my @xr=$x1>$x2?($x2..$x1):($x1..$x2);
		my @yr=$y1>$y2?($y2..$y1):($y1..$y2);
		foreach my $y(@yr){
			foreach my $x(@xr){
				 $self->{grid}->[$y]->[$x]='⠀';
			}
		}
	}
}



# Pixel plotting primitives for shapes using Bresenham (Algorithm::Line::Bresenham)

=head3 C<$canvas-E<gt>line($x1,$y1,$x2,$y2,$value)>  
Uses Algorithm::Line::Bresenham to draw a line from C<$x1,$y1> to C<$x2,$y2>.
The optional value C<$value> sets or unsets the pixels. If C<$value> is a 
valid colour (see below) the line will be drawn with that colour.
=cut

sub line{
    push @_, 1 if @_ == 5;    # final optional parameter is set to one if not given
	my ($self,$x1,$y1,$x2,$y2,$value)=@_;
	my $setRef=\&Term::Graille::BresenhamPlot;
	my @points=Algorithm::Line::Bresenham::line($x1,$y1,$x2,$y2,$setRef,[$self,$value]);
}


=head3 C<$canvas-E<gt>circle($x1,$y1,$radius,$value)>  
Uses Algorithm::Line::Bresenham to draw a circle centered at C<$x1,$y1>
with radius C<$radius> to C<$x2,$y2>.
The optional value C<$value> sets or unsets the pixels. If C<$value> is a 
valid colour (see below) the line will be drawn with that colour.
=cut

sub circle{
    push @_, 1 if @_ == 4;
	my ($self,$x1,$y1,$radius,$value)=@_;
	my @points=Algorithm::Line::Bresenham::circle($x1,$y1,$radius);
	$self->set(@$_,$value) foreach (@points);
}


=head3 C<$canvas-E<gt>ellipse_rect($x1,$y1,$x2,$y2,$value)>    
Uses Algorithm::Line::Bresenham to draw a rectangular ellipse,  (an 
ellipse bounded by a rectangle defined by C<$x1,$y1,$x2,$y2>).
The optional value C<$value> sets or unsets the pixels. If C<$value> is a 
valid colour (see below) the line will be drawn with that colour.
=cut

sub ellipse_rect{
    push @_, 1 if @_ == 5;
	my ($self,$x1,$y1,$x2,$y2,$value)=@_;
	my @points=Algorithm::Line::Bresenham::ellipse_rect($x1,$y1,$x2,$y2);
	$self->set(@$_,$value) foreach (@points);
}

=head3 C<$canvas-E<gt>quad_bezier($x1,$y1,$x2,$y2,$x3,$y3,$value)>    
Uses Algorithm::Line::Bresenham to draw a quadratic bezier, defined by
end points C<$x1,$y1,$x3,$y3>) and control point C<$x2,$y2>.
The optional value C<$value> sets or unsets the pixels. If C<$value> is a 
valid colour (see below) the line will be drawn with that colour.
=cut


sub quad_bezier{
    push @_, 1 if @_ == 7;
	my ($self,$x1,$y1,$x2,$y2,$x3,$y3,$value)=@_;
	my @points=Algorithm::Line::Bresenham::quad_bezier($x1,$y1,$x2,$y2,$x3,$y3);
	$self->set(@$_,$value) foreach (@points);
}


=head3 C<$canvas-E<gt>thick_line($x1,$y1,$x2,$y2,$thickness,$value)>    
Uses Algorithm::Line::Bresenham to draw a thick line, defined by
end points C<$x1,$y1,$x2,$y2>) and thickness C<$thickness>.
The optional value C<$value> sets or unsets the pixels. If C<$value> is a 
valid colour (see below) the line will be drawn with that colour.
=cut


sub thick_line{
    push @_, 1 if @_ == 6;	
	my ($self,$x0,$y0,$x1,$y1,$thickness,$value)=@_;
	my @points=Algorithm::Line::Bresenham::thick_line($x0,$y0,$x1,$y1,$thickness);
	$self->set(@$_,$value) foreach (@points);
} 


`$canvas->varthick_line($x0,$y0,  $x1,$y1, $left,$argL, $right,$argR, $value);`  Uses Algorithm::Line::Bresenham to draw a variable thickness, defined by
end points C<$x0,$y0,$x1,$y1>) and thickness defined by two user defined functions, each function taking as arguments C<argE<lt>L|RE<gt>, $pos, $len>
and returning thickness of the left and right sides
of the line. The optional value C<$value> sets or unsets the pixels.
If C<$value> is a valid colour (see below) the line will be drawn with that colour.




`$canvas->polyline($x1,$y1,....,$xn,$yn,$value)`   Uses Algorithm::Line::Bresenham to draw a poly line, form a sequences of points. The optional value `$value` sets or unsets the pixels. If `$value` is a valid colour (see below) the line will be drawn with that colour.


=head2 Character Level Functions;
=head3 C<$canvas-E<gt>scroll($direction,$wrap)>    
Scrolls in C<$direction>.  $direction may be
"l", "left", "r","right", "u","up","d", "down". 
Beacuse of the use of Braille characters, up/down scrolling is 4 pixels 
at a time, whereas left right scrolling is 2 pixels at a time. If 
C<$wrap> is a true value, the screen wraps around.
=cut

sub scroll{
	my ($self,$direction,$wrap,$numberOfChar)=@_;
	$numberOfChar//=1;$wrap//=0;
	for($direction){
		/^r/i && do{
			foreach my $row (0..$#{$self->{grid}}){
				my @r=@{$self->{grid}->[$row]};
				my @end=splice @r, -$numberOfChar, $numberOfChar;
				@end=('⠀')x$numberOfChar unless $wrap;
			#	unshift(@r,$wrap?@end:(('⠀')x$numberOfChar));
				$self->{grid}->[$row]=[@end,@r];
			}
			last;
		};
		
		/^l/i && do{
			foreach my $row (0..$#{$self->{grid}}){
				my @r=@{$self->{grid}->[$row]};
				my @end=splice @r, 0, $numberOfChar;
				@end=('⠀')x$numberOfChar unless $wrap;
			#	push(@r,$wrap?@end:(('⠀')x$numberOfChar));
				$self->{grid}->[$row]=[@r,@end];
			}
			last;
		};
				
		/^d/i && do{
				my @r=@{$self->{grid}};
				my @end=splice @r, 0, $numberOfChar;
				@end=([('⠀')x ($self->{width}/2+($self->{width}%2?1:0))])x$numberOfChar unless $wrap;
			#	push(@r,$wrap?@end:(([('⠀')x ($self->{width}/2+($self->{width}%2?1:0))])x$numberOfChar));
				$self->{grid}=[@r,@end];
			last;
		};
				
		/^u/i && do{
				my @r=@{$self->{grid}};
				my @end=splice @r, -$numberOfChar, $numberOfChar;
				@end=([('⠀')x ($self->{width}/2+($self->{width}%2?1:0))])x$numberOfChar unless $wrap;
			#	unshift(@r,$wrap?@end:(([('⠀')x ($self->{width}/2+($self->{width}%2?1:0))])x$numberOfChar));
				$self->{grid}=[@end,@r];
			last;
		};		
	}
}


`$canvas<blockBlit($block,$gridX, $gridY)>` Allows blitting a 2d arrays to a grid location in the canvas.  Useful for 
printing using a Graille font.


=head3 C<$canvas-E<gt>exportCanvas($filename)> , C<$canvas-E<gt>importCanvas($filename,[$toBuffer])>
This allows the loading and unloading of a canvas from a file.  There is
no checking of the dimension of the canvas being imported at the moment.
Import can be direct to the canvas, the function return the loaded data
as an ArrayRef, the optional c<$toBuffer> parameter, if true prevents 
loading the data onto the canvas.
=cut