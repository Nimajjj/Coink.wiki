### Prerequisites
* All .dll needed can be found in the [./dependencies](https://github.com/Nimajjj/Coink/tree/main/dependencies) directory and must be put next to your executable in your build folder.
* [SDL2](https://www.libsdl.org/), [SDL_image](https://wiki.libsdl.org/SDL_image/FrontPage), [SDL_ttf](https://www.libsdl.org/projects/old/SDL_ttf/) must be installed before any Coink usage.

### Installation
* Library build instruction [WIP]
* Recommended project structure: 

```
.
├──  build/
│    └── *.dll
├──  include/
│    ├──  Coink/
│    │    └── *.h
│    └──  SDL2/
├──  lib/
│    ├──  Coink/
│    │    └── *.a
│    └──  SDL2/
│    src/
│    └── *.cpp
└──  CMakeLists.txt
```

### Hello Coink !

In this exemple a window is created and "Hello Coink!" is print in it.
```c++
#include "engine.h"

int main(int argc, char** argv) {
    Coink("Coink [DEMO] v0.1.1", 1280, 720);

    while (ShouldNotQuit()) {
        LoopBegin();

        Print("Hello Coink!", 0, 0, 32);

        LoopEnd();
    }

    Close();
    return 0;
}
```

<img src="ressource/hello_coink.png" alt="coink logo" style="width:640px;">
