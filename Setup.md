# Compiling Birb2D

## Dependencies
This list might evolve and might not be up-to-date. The package names are from ubuntu, but should be quite similar for other distributions
- libfluidsynth-dev
- libxmp-dev
- libflac-dev
- libopusfile-dev
- libsdl2-dev
- g++
- cmake
- doxygen (optional)

## Compiling
```sh
mkdir build
cd build
cmake ..
make -j$(nproc)
```
The CMakeLists.txt has some extra options at the top. They can also be listed by running the command `cmake -LA`. Build options related to Birb2D should be at the bottom of the output.

## Running the tests
If the tests were compiled, you can run all of the tests by running `build/tests/test`. To skip all timing, audio and graphis related things run the tests with this command `test -tce="*rendering*,*audio*,*timer*"`.

# Using Birb2D
There's a project wizard located at `build/utils/birb-project` that makes creating new projects quite simple. It also uses a symlink for adding the Birb2D source code to the new project to skip cloning it again. The project wizard creates a simple hello world program that opens a black screen.

To compile this project, the process is pretty much the same as for Birb2D. Create a build directory and run `cmake .. ; make -j$(nproc)`.


---
# Legacy instructions
These are only for historical purposes and aren't used in the new versions that use CMake

## Requirements for compiling Birb2D
### SDL2 libraries
- [SDL2](https://www.libsdl.org/download-2.0.php)
- [SDL2_image](https://www.libsdl.org/projects/SDL_image/)
- [SDL2_ttf](https://github.com/libsdl-org/SDL_ttf)
- [SDL2_mixer](https://www.libsdl.org/projects/SDL_mixer/)
- [SDL2_gfx](https://www.ferzkopp.net/wordpress/2016/01/02/sdl_gfx-sdl2_gfx/)

### Compiler and the build system
- GCC (g++)
- Make
- doxygen (optional)

### Installing dependencies without a package manager
https://github.com/Toasterbirb/SDL2-installer

This script will download all of the SDL2 dependencies and compile them from source. The script handles dependency checking etc. so it will let you know if something is missing. If you have to resort to scripts like this though, I'm pretty sure you already know how to compile SDL2 from source yourself or install the development binaries etc. from the website.

## Compiling
### Shared library
This should be compiled as the normal user before running `sudo make install` even if you are going to install the static library, since `make install_static` will link the static library for you. Compiling the object files etc. before running the install command as root avoids permission issues. This doesn't apply though if you are going to set a custom DESTDIR to a directory where your normal user has permissions to write to
```sh
make -j$(nproc) engine_lib
```

### Install the library and headers
```sh
make install
```
if you want to uninstall the library / headers for some reason
```sh
make uninstall
```

### Install static library and headers
This will get rid of the shared library to make linking easier. Make sure to install the shared library back if you need that. Doing so will automatically remove the static library.
```sh
make install_static
```

### Compile tests
```sh
make -j$(nproc) test
```

### Run quick non-graphical/delayed tests
```sh
make -j$(nproc) run_quick_tests
```

### Run all tests
```sh
make -j$(nproc) run_tests
```

### Generate doxygen docs
```sh
doxygen doxygen_config
```