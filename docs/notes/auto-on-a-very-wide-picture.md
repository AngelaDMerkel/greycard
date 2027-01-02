# Auto on a very wide picture under Film

The viewport samples the middle row when the picture ends before the
first row of its grid. The scene kept for Auto under Film missed this
case. At 4096 by 4 pixels its step is eight, so row four is already
outside the picture. White balance had no samples and Light had an
empty histogram. Both now read row two, as the viewport does with Film
off. Where a grid row fits, the samples stay the same.
