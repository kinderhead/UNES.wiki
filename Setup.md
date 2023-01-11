# Setup

To start, grab a copy of the library from Github Actions or build it yourself. Check out the README for more information on which one to get.

## First program

The most basic example is just initializing the library and an empty game loop.

``` c
#include <unes.h>

int main(int argc, const char** argv) {
    unes_init();
    unes_ppu_enable();

    // Initialize tile data and palettes
    // unes_set_tile_data(tile_data, sizeof(tile_data));
    // unes_set_palette(0, (Palette){0x00, 0x01, 0x02, 0x03});

    while (unes_render()) {
        // Game code here
    }

    unes_finish();
}
```

UltraNES tries to be as close to the original as possible while not making it too difficult to use. If you are not sure exactly what a function does or how to do something, then check out the [Nesdev wiki](https://www.nesdev.org/wiki/Nesdev_Wiki). There's a good chance that you'll find what you're looking for there. You can also check out the documentation [here](https://kinderhead.github.io/UNES/files.html).

## Further steps

If you plan to follow along with these tutorials, then you might need the Super Mario Bros. CHR-ROM data. Go to [this](https://github.com/kinderhead/UNES#examples) section in the README for steps in extracting it. You could instead use your own or another.
