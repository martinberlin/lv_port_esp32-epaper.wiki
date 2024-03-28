In this WiKi section I will add some Notes, errors and tips that I've got searching in the [from LVGL 7 to 8.3](https://github.com/martinberlin/lv_port_esp32-epaper/issues/12) (Issue 12)

## How to test this

clone this repository using branch lvgl-83
https://github.com/martinberlin/lv_port_esp32-epaper/tree/12/lvgl-83 (And updating all submodules to latest stand)

 git submodule update --recursive --remote

Only thing pending is to correct examples since they need some minor alterations so they compile in ESP-IDF 5.1 will check in the next iteration to fork also *lv_examples*

> How to print LVGL version

```c
printf("LVGL version %d.%d\n\n", LVGL_VERSION_MAJOR, LVGL_VERSION_MINOR);
```

> Initializing the display is different in [version 8.3](https://forum.lvgl.io/t/lv-disp-buf-t-in-version-8-0/5511)

```c
static lv_disp_draw_buf_t draw_buf;
static lv_color_t buf1[BUFSIZE];
lv_disp_draw_buf_init(&draw_buf, buf1, NULL, BUFSIZE);
/*Initialize the display*/
  static lv_disp_drv_t disp_drv;
  lv_disp_drv_init(&disp_drv);
  disp_drv.hor_res = screenWidth;
  disp_drv.ver_res = screenHeight;
  disp_drv.flush_cb = my_disp_flush;
  disp_drv.draw_buf = &draw_buf;
  lv_disp_drv_register(&disp_drv);
```

After upgrading LVGL component to 8.3 multiple errors raised:
https://github.com/adafruit/Adafruit_LvGL_Glue/issues/2 Partly solved enabling user_data but also there are many others in the examples itself that need to be corrected line-by-line (Due to IDF >= 5 being picky with INT types Ex. **printf** and derivatives)

> [Setting resolution](https://forum.lvgl.io/t/set-resolution-at-runtime/310): In v8.3 the VER_MAX HOR_MAX resolution is not anymore in the menuconfig area and it can be set directly in lv_conf or dynamically

```c
  /*Set the resolution of the display*/
    disp_drv.hor_res = LV_HOR_RES_MAX;
    disp_drv.ver_res = LV_VER_RES_MAX;
```

## Pending research points and alternatives

Check Lanistor take to make it faster using a mutex:
https://github.com/flickerlist/lvgl_epaper_drivers/blob/release/monochrome/lvgl_tft/epdiy_epaper.cpp

[more details will come later]