# SDL Filter Challenge Summary

This challenge asks for a universal camera filter for a self-driving lab using an Opentrons OT-2 robot. The robot mixes red, yellow, blue, and white paint in a 24-well plate while a phone camera photographs it for a CEID optimizer. When lighting shifts, auto-exposure drifts, or an object blocks a well, the camera misreads the paint.

## Filter Pipeline (filter_leaderboard.py)

The leaderboard filter corrects exposure and color shifts in linear light, compresses lightness variations, and flags spoiled wells using a small neural network.

1. Black level correction
The camera lifts its blacks when the scene changes, washing out colors. The function `black_level` locates the black metal clip above wells A5 and A6 and takes the median of the darkest 10% of pixels in a local box. If visible, `fix_black` maps that measured level back toward a target black of 5.0 with strength 1.5 while keeping 255 fixed.

2. Inter-well plastic white balance (tint removed)
The starter filter assumes the plastic between wells is neutral, but it is translucent and absorbs roughly 25% of the color from the four neighboring wells. `white_from_plastic` converts pixels to linear light, measures the median RGB of each of the 15 inter-well spots and their four neighboring wells, and solves for the true white:

spot = ALPHA * white + BETA * mean_of_4_neighbours

Here, `ALPHA = 0.645` and `BETA = 0.25`.

3. Outer rim white reference
`white_from_rim` samples short strips just outside the outer wells along the plate's edge, averaging 3x3 pixel neighborhoods to reduce JPEG noise. It requires at least 6 visible strips to return an estimate.

4. Combining white references and scaling
If the rim estimate is available, it is combined with the inter-well plastic estimate using a geometric mean with `RIM_WEIGHT = 0.5`. Each channel is then scaled in linear light so the combined white matches `info["plastic"]`, and converted back to sRGB.

5. Lightness squeeze
Because auto-exposure changes mostly shift lightness rather than hue or saturation, `squeeze_lightness` converts the corrected image to CIELAB and pulls lightness L toward `L0 = 60.0` using factor `LK = 0.42`:

L2 = L0 + LK * (L - L0)

It then converts back to sRGB while leaving the a and b color channels intact.

6. Spoiled well detection
`well_features` extracts 19 relative features per well (color deviation from median, glare-like white fraction, dark and bright fractions, desaturation, center vs. edge difference, directional gradient, surround brightness relative to other wells, and relative luminance). A 2-hidden-layer neural network with pre-trained weights scores each well, and `find_bad_wells` flags any well with probability at or above `THRESHOLD = 0.3900`.

## Interface and Scoring

The filter exposes `correct(image, info)` and returns `(corrected_image, bad_wells)`. Performance is scored with:

Score = Match + Stable / 2 + 20 * max(0, 0.85 - Kept) + 2 * (1 - Flags)

Lower is better. Match and Stable use CIEDE2000, Kept requires retaining at least 85% of color differences between recipes, and Flags is the F1 score on anomalous wells. All evaluation runs on CPU within 10 seconds per photo with no hardcoded photo lists or color lookups.

