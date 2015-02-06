ColorMatrix1 and ColorMatrix2 are matrixes to transform Camera RGB to XYZ D50. [1]

In Adobe Standard profiles, one is given for illuminant A (2856°K), the other for illuminant D65 (6504°k) [2];
Inother profiles the illuminants can be different, and they are specified in the CalibrationIlluminant1 and CalibrationIlluminant2 tags.

Definition of Standard Illuminants can be found at [3]

In order to render the image at a given Color Temperature, the two ColorMatrix tables are linearly interpolated [2] to find the desired Kelvin point.

Thus, if we are searching for the table to render a 5000°K, the rendering module linearly interpolates the matrixes 2856°K and 6504°K to create the right table.

# Hypotesis: shift the reference illuminants values

In order to force the rendering engine to go under the 2000°K limit, we can try to shift the two matrixes to "fake" the reference colors:
For example, to reach 300°K, we must interpolate the current ColorMatrix values and shift them by -2556°K; so that the Illuminant A matrix actually contains 300°K values, and D65 matrix contains 6204°K values.

# Hypotesis: change the CalibrationIlluminant indexes

Another way to work would be just to change the Illuminant A values (by interpolating as above) and then defining that ColorMatrix as a Custom Illuminant, but in that case we would hit the hard limitation of the Color temp cursor, which cannot go under 2000°K.(in other words, even giving a 0-100000°K range to the two matrixes, ACR and LR will still operate between 2000°K and 50000°K).

### Links

[1] https://forums.adobe.com/thread/662040

[2] http://www.boscarol.com/blog/?p=8026

[3] http://en.wikipedia.org/wiki/Standard_illuminant

http://www.odelama.com/photo/Developing-a-RAW-Photo-by-hand/

http://www.odelama.com/photo/Developing-a-RAW-Photo-by-hand/Developing-a-RAW-Photo-by-hand_Part-2/