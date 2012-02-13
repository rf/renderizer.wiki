# Renderizer

## DPI of Illustrator Files

The Illustrator AppleScript interface does not accept a DPI property when
exporting images; it does, however, accept a scaling property. So, the DPI
is assumed to be 72, and the scaling property given to Illustrator is based
off of this assumption.

When making new files in Illustrator, choose a document profile with a ppi
of 72. Then, the width and height you specify will be the width and height
of the image created with a dpi of 72 specified in your images.yaml file.

## DPI of Inkscape Files

Inkscape seems to default to 90 DPI. So, instead, specify the size of your
image in points. Then, the width and height you specify will be the width and
height of the image created with a dpi of 72 specified in your images.yaml
file.

## This doesn't work with my version of Illustrator!

I'm sorry to hear that. Unfortunately, Adobe's AppleScript interface for
Illustrator is notoriously crappy. The version of Illustrator I have is
CS5, and it works for me. If you can get it working with an older version
of Illustrator, open a pull request or send me the code and I'll integrate
it.

## How can I render images with x?

You'll need to add another render backend. This will involve writing a
function that accepts input, output, and dpi parameters. Then, you add
this function to the `backends` dict in the `compile` function.
