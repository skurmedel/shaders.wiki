# gamma_correct.glsl

The following standards are supported:

- "sRGB"        IEC 61966-2-1:1999     
                Most computer screens use this transfer function. If you are making a PC game, you want these. 

- "Rec.709"     ITU-R Recommendation BT.709
                HDTV's, etc.

To be implemented is:

- "Rec.2020"    ITU-R Recommendation BT.2020 
                4K, 8K, UHDT. This function is very similar to Rec.709
                but we support additional control for 10 and 12 bit 
                systems as recommended by the standard (overkill? yes.)

Rec.709's transfer function seems pretty much identical to Rec.601 so the 
older standard has no corresponding functions.

Most implementations take the form of a *linearize function and a 
*gamma_correct function. The first one takes gamma correct input, 
and transforms it into a linear space.

The second one takes linear space input and gamma corrects it. As such they are obviously each other's inverse.

Care has been taken so that the standard functions all have the same 
signature, so you can use a macro or define and swap 'em out for different
targets.

For neat freaks the following defines can be used to remove functionality 
not desired in the final compilation (although the compiler probably will
optimise it away anyhow):

* `GAMMA_CORRECT_NO_SRGB_SUPPORT`
* `GAMMA_CORRECT_NO_REC709_SUPPORT`
* `GAMMA_CORRECT_NO_REC2020_SUPPORT`

There's also `GAMMA_CORRECT_ONLY_SRGB_SUPPORT` that is effectively ifdefing 
out all the other standards.

## sRGB functions

`vec3 srgb_gamma_linearize(in vec3 rgb)`

Takes an sRGB gamma corrected triple and linearizes it.

The input is assumed to be gamma corrected according to the sRGB standard.

The sRGB gamma function is not just pow(x, 2.2), but instead a function that
is linear close to black and non-linear for brighter colours.

`vec3 srgb_gamma_correct(in vec3 rgb)`

Takes a linear colour triple and gamma corrects it according to sRGB standards.

### Example usage

```
vec3 rgb = texture(tex, pos).rgb;
vec3 linear = srgb_gamma_linearize(rgb);
/* calculate some stuff requiring linear space... */
vec3 display_colour = srgb_gamma_correct(rgb);
```

## Rec.709 functions

`vec3 rec709_gamma_linearize(in vec3 rgb)`

Takes an Rec.709 gamma correct value and linearizes it.

Like the sRGB standard the gamma function isn't a straight power function,
it uses two parts, one linear close to black. It is pretty similar to the 
one in sRGB but not on a negligeable level.

`vec3 rec709_gamma_correct(in vec3 rgb)`

Takes a linear colour triplet and gamma corrects it according to Rec.709.



