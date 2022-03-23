## Requirements for compiling Birb2D
### SDL2 libraries
- SDL2
- SDL2_image
- SDL2_ttf
- SDL2_mixer
- SDL2_gfx

### Compiler and the build system
- GCC (g++)
- Make
- rsync (optional)
- doxygen (optional)

## Compiling
### Shared library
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