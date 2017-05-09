# Lab 1: Raytracing a Sphere

In this lab, you will learn how to implement a very simple ray tracer that does the following things:

* Set up a pinhole camera
* Generate primary rays for this camera
* Ray-trace a sphere

## Getting set up

If you haven't done so, please clone icg into some folder. For this example, it will be cloned into the Desktop (~/Deskop). We can do this by opening a terminal and entering the following (alternatively, you can download the source code zip archive to the Desktop and extract it):

`~: git clone https://github.com/drebain/icg.git ~/Desktop/icg`

Once it is cloned (or unzipped) do one of the following:

* In the same terminal, type:

```
~: cd Desktop/icg
~/Desktop/icg: open -a "Qt\ Creator.app" CMakeLists.txt
```

* or, open Qt Creator, and go to "File > Open File or Project..." and select `Desktop/icg/CMakeLists.txt`.

## The Camera

Here we will implement a simplified version of a Pinhole camera. This camera is defined by a position and an orientation (up and forward directions), and allows us to create a *primary ray* for each pixel in the output image. As a simplification, we can assume that the camera is located at the origin and that its forward and up vectors are the unit y and z vectors.

A simple way to calculate the rays can be derived from the pinhole camera model. We know that all light rays that contribute to the image pass through the (infinitely small) pinhole. If we imagine that there is an image sensor placed behind the pinhole, we can find the direction of the ray for a given pixel by subtracting the pixel's position in space from the pinhole's position.

