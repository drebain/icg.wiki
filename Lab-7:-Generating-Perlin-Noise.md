# Lab 7: Generating Perlin Noise

In this lab, you will implement CPU-based generation of static Perlin noise. The resulting noise image may be used as a heightmap to create somewhat realistic terrain.

For this exercise you will add to the code in the `assignment3` subfolder, as it is part of your 3rd assignment.

## Generating one Octave of Noise

You are provided with code that will set up the random gradients and distance vectors for calculating the noise value. Your task is to perform the necessary dot-products and bi-linear interpolation as described [here](http://flafla2.github.io/2014/08/09/perlinnoise.html) to complete the computation.

## Combining Octaves Together

Each octave of noise has an associated frequency. We can achieve better looking fractal noise if we combine together multiple octaves with increasing frequency and decreasing magnitude. Try modifying the noise generation to generate multiple octaves of noise by looping through the generation process, doubling the period and halving the amplitude at each step.