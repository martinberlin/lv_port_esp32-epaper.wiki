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
