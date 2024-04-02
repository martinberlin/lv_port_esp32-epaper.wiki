Make sure to double check this in menuconfig settings:

    → Component config → LVGL configuration → Color settings
    Color depth. (8: RGB232)

Check that the display width and height dynamic settings in the display configuration match the ones that your display is using. 

```C
#define DISPLAY_WIDTH 1024
#define DISPLAY_HEIGHT 768
/* Backward compatibility for LV_HOR_RES_MAX & LV_VER_RES_MAX */
#define LV_HOR_RES_MAX DISPLAY_WIDTH
#define LV_VER_RES_MAX DISPLAY_HEIGHT
```

This should be refactored later to use epd_width() and epd_height() dynamically so it does not need to be a constant.

## Monochrome 16 grays vs Kaleido color filter

Taking a look at how it's defined currently in the lvgl_epaper_drivers component submodule:

**epdiy_epaper_mono.cpp**   -> 16 grays version

_**epdiy_epaper.cpp**_   -> Kaleido (Model SC1452)

At the moment there is not a switch in the menuconfig to use this 2 different epaper setup drivers. Please rename it until we have a solid version. It's certainly not a great idea to use a conditional to check if it's color or monochrome every-time the callback functions are called.

IMPORTANT!  No matter what epdiy version of driver you use, make sure that the right display is initialized:

     epd_init(&epd_board_v7, &MY_EPD_DISPLAY, EPD_LUT_64K);