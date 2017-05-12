# Dependencies

## Windows

 - Install [CMake](https://cmake.org/download/): needed to build your code.
 - Install [Visual Studio Community](https://www.visualstudio.com/downloads/): comes with the MSVC compiler (see notes at bottom). During the install, select only "Microsoft Foundation Classes for C++". This will save you some space in your drive, and we really don't need the rest of the stuff that comes bundled with it.
 - Install [Qt Creator](https://download.qt.io/archive/qt/5.8/5.8.0/): IDE for C++ and GLSL.
 - (Optional, but a good idea either way) Install [Git](https://git-scm.com/downloads): version control.

## Mac

 - Install XCode (the g++ compiler and git are distributed therein)
 - Install Command Line Tools for Xcode (google how as it changes according to your OS version)
 - Install [homebrew](http://brew.sh): package manager to install libraries
 - Install [Qt Creator](https://download.qt.io/archive/qt/5.8/5.8.0/): IDE for C++ and GLSL.

Finally we use homebrew to install all dependencies (execute these one by one in terminal):

```
brew install cmake
brew install eigen
brew install pkgconfig
```

When we start working on OpenGL you will also need these (not necessary for ray tracing):

```
brew install homebrew/core/glfw3
brew install glew
brew install anttweakbar
```

# Opening the icg project from within QtCreator

 - download the zip or clone the repository
 - open Qt Creator
 - browse the menu "file -> Open File or Project..."
 - select icg/CMakeLists.txt

**Important note**: the CMakeLists to be opened is the one in the main icg folder and **not** the one in the raytrace subfolder!