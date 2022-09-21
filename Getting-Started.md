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
│    │    └── *.h
├──  lib/
│    ├──  Coink/
│    │    └── *.a
│    └──  SDL2/
│    │    └── *.a
│    src/
│    └── *.cpp
└──  CMakeLists.txt
```

### Hello Coink !

Minimal code to open a windows and print a message with Coink.

```
#include "engine.h"

int main(int argc, char** argv) {
    Engine engine = {"Coink [DEMO] v0.1.1", 1280, 720, 60};

    bool should_quit = false;
    while (!should_quit) {
        engine.LoopBegin(should_quit);

        engine.RenderBegin();
        engine.Print("Hello Coink!", 255, 255, 32);
        engine.RenderEnd();

        engine.LoopEnd();
    }

    engine.Close();
    return 0;
}
```

<table>
<tr>
<th>
CODE
</th>

<th>
DESCRIPTION
</th>
</tr>
<tr>
<td>

```c++
Engine engine = {"Coink [DEMO] v0.1.1", 1280, 720, 60};
```

```c++
// definition
Engine(const std::string& wname, const int& w, const int& h, const int& fps = 60);
```

</td>
<td>

Instancing `Engine()` object which has all necessary methods for Coink engine.



</td>
</tr>

<tr>
<td>

```c++
bool should_quit = false;
while (!should_quit) {
```

</td>
<td>

Beginning of the main loop which is called every tick.
One tick = (1/X) seconds where X is the max framerate defined when instancing Engine application.

By default, it's called every 1/60FPS ≈ 0.0167 seconds.

</td>
</tr>

<tr>
<td>

```c++
engine.LoopBegin(should_quit);
```

</td>
<td>
Beginning of the logical loop, all logical stuff should be after that.
It handles the closing of the window with the `should_quit` var.
</td>
</tr>

<tr>
<td>

```c++
engine.RenderBegin();
```

</td>
<td>
Rendering loop. Everything rendered before is cleared to prepare the screen to new rendering.
All rendering stuff must be put between the `RenderBegin()` and `RenderEnd()`.
</td>
</tr>

<tr>
<td>

```c++
engine.Print("Hello Coink!", 255, 255, 32);
```
```c++
// definition :
void Print(const std::string& text, const int& x, const int& y, const int& size = 64);
```

</td>
<td>

Engine.Print is a utility function which print a message on screen.
In this case it prints `Hello Coink!` at position (x: 255, y: 255) int font size 32;

</td>
</tr>

<tr>
<td>

```c++
engine.RenderEnd();
engine.LoopEnd();
```

</td>
<td>
End of the rendering and local loop.
</td>
</tr>
</table>

<br>

<img src="ressource/hello_coink.png" alt="coink logo" style="width:50%;">
### Congrats !