# Backgrounds

In the default configuration, UNES stores a background of dimensions 64x60. Enough for 4 screens of data. The original NES only had room for 2 and had an option for them being vertical or horizontal.

Make sure you have obtained the Super Mario Bros. CHR-ROM. First we have to load the tile data.

Create a buffer to hold the data.
``` c
uint8_t tile_data[8192];
```

Alternatively:
``` c
uint8_t* tile_data = malloc(8192);
```

Next load the CHR-ROM created using `smb_extractor.py`.
``` c
FILE* file = fopen("smb.chr", "rb");
fread(&tile_data[0], 1, 8192, file);
fclose(file);
```

Now let UNES know where your data is stored.
``` c
unes_set_tile_data(tile_data, 8192);
```

UltraNES does not copy `tile_data`. It gets data directly from your buffer. Make sure it does not get freed before exiting the program. This is so you can easily modify the tile data anytime. `unes_get_tile_data(size_t)` returns a single tile's data if needed.

Add a palette so the tiles are not grey.
``` c
unes_set_palette(0, (Palette){0x00, 0x36, 0x17, 0x0F});
```

There are only a limited colors you can choose from. This is one that Super Mario Bros. uses.

If you try to run the program now, you will see many copies of a portion of Mario's head. This is because that is the first tile in the CHR-ROM.
``` c
unes_fill_bg_alt(256 + 0x24, 0);
```

The above clears the screen to an empty tile. Normally the background and OAM gets its own section of 256 tiles to use. In UNES, however, both can use any tile. The `0x24`th tile of the 2nd page is an empty one. One problem, the screen is black. The first palette color is always transparent, so we need a background color.
``` c
unes_set_background_color(0x22);
```

Now tiles can be placed.
``` c
unes_set_bg_tile_alt(256 + 0x45, 0, 1, 1);
unes_set_bg_tile_alt(256 + 0x45, 0, 2, 1);
unes_set_bg_tile_alt(256 + 0x47, 0, 1, 2);
unes_set_bg_tile_alt(256 + 0x47, 0, 2, 2);
```

`unes_set_bg_tile_alt` is used instead of `unes_set_bg_tile` because creating a struct in C requires extra syntax, so `unes_set_bg_tile_alt` is shorter.

If you run the program you should see the classic brick block.

To scroll the screen, all you have to do is call `unes_set_scroll`. Negative values are supported. It automatically wraps the screen when needed. To prevent unwanted overflows if the screen scrolls infinitely, call `unes_get_scroll` somewhere to reset your variables. Example:

``` c
unes_set_scroll(x, y);
...
unes_get_scroll(&x, &y);
```

`unes_get_scroll` will always return the smallest possible representation of the scroll.
