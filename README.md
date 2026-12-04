
## install vcpkg

Clone git repo into a directory of your choice

> https://github.com/microsoft/vcpkg

then run

> bootstrap-vcpkg.bat

add vcpkg to your path if you want to use it from any directory


## install vcpkg packages

```
vcpkg install sdl2
vcpkg install sdl2-image
vcpkg install glm
```

## build with vcpkg

Add this option when creating your cmake project
-DCMAKE_TOOLCHAIN_FILE=<your_path_to_vcpkg_repo>\vcpkg\scripts\buildsystems\vcpkg.cmake


from the root of the project run

> cmake -DCMAKE_TOOLCHAIN_FILE=<your_path_to_vcpkg_repo>\vcpkg\scripts\buildsystems\vcpkg.cmake -DCMAKE_BUILD_TYPE=Debug -S . -B build/debug

## build on Linux (Arch)

No vcpkg needed, the system packages work (glm falls back to the copy in `libs/glm`):

```
sudo pacman -S --needed cmake sdl2_image
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug -j
cd build/debug && ./ParticleSystem
```

Run it from the build directory, the assets are loaded relative to the working directory.
