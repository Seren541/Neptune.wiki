# On making statically linked executables

I have attempted to make Neptune statically linked, by using an alpine chroot
I succeeded in building libappimage in the chroot, and extracting all the static libraries from it, however, some the dependancies were all still dynamic. Out of all the libraries that libappimage is dynamically linked to, only llzma could be statically linked. This means I would have to build these libraries in my chroot, and their dependencies, and so forth.
This being said, this is the closest I got to static executables, and therefore nearly full cross distro compatibility:

```
gcc -static src/AppRun.c -o test/AppRun -Wno-format-truncation
g++ src/main.c libappimage_static.a libappimage_shared.a libappimage_hashlib.a ../*.a -o test/Neptune -lcairo -lz -lgio-2.0 -lgobject-2.0 -lglib-2.0 -lrsvg-2 -llzma
gcc -static src/installer.c -o test/installer
gcc -static src/root.c -o test/neproot
```