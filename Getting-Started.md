## Getting started [WIP]

### Prerequisites
* All .dll needed can be found in the [./dependencies](https://github.com/Nimajjj/Coink/tree/main/dependencies) directory and must be put next to your executable in your build folder.
* [SDL2](https://www.libsdl.org/), [SDL_image](https://wiki.libsdl.org/SDL_image/FrontPage), [SDL_ttf](https://www.libsdl.org/projects/old/SDL_ttf/) must be installed before any Coink usage.

### Installation

### Hello Coink !
```
#include "engine.h"

int main(int argc, char** argv) {
    Engine engine = {"Coink [DEMO] v0.1.1", 1280, 720, 60};

    bool should_quit = false;
    while (!should_quit) {
        engine.LoopBegin(should_quit);

        engine.RenderBegin();
        engine.Draw(
            DRAW_FILL_RECT,
            COLOR_RED,
            255, 255,
            500, 200
        );
        engine.Print("Hello Coink!", 255, 255, 32);
        engine.RenderEnd();

        engine.LoopEnd();
    }

    engine.Close();
    return 0;
}
```

