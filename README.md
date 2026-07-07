Note: I adapted the code to python from Shi et al, 2022 (https://www.nature.com/articles/s41467-022-32341-w) when I had realigned our home built lattice light sheet microscope. 
the goal was to understand the lattice pattern generation. 

for single bessel generation: 
use the single_bessel_generator.ipynb - can be used to generate square and hex lattices provided you know how to make the spacing right. this code works by adding single bessel beams in the fourier plane with a certain phase ramp. remember, that spacing between individual bessel beams can result in an interference pattern that looks like a square or a hex lattice. 

for Multibeam square lattice: 
use the Multibeam_square_lattice_generator.ipynb (-_-)
the way this works is by adding wavevectors (4 in the case for square lattice generation) according to the size of the annulus being used. This forgoes the need to figure out spacing between the beams since it constructs the illumination required based on the the construction of the fourier plane. 
this has the functionality to tilt the slm_pattern_displayed to ensure that the pattern generated is coplanar with the detection objective. However this is done before saving the image. 

for Hex pattern: 
use the Hex_lattice_generator.ipynb
Adds six wavevectors to the back pupil. Same concept. --needs work
