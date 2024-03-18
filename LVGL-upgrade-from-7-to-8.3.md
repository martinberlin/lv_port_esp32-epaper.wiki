In this WiKi section I will add some Notes, errors and tips that I've got searching in the [from LVGL 7 to 8.3](https://github.com/martinberlin/lv_port_esp32-epaper/issues/12) (Issue 12)

> How to print LVGL version

```c
printf("LVGL version %d.%d\n\n", LVGL_VERSION_MAJOR, LVGL_VERSION_MINOR);
```

> Initializing the display is different in [version 8.3](https://forum.lvgl.io/t/lv-disp-buf-t-in-version-8-0/5511)

```c
static lv_disp_draw_buf_t draw_buf;
static lv_color_t buf1[screenWidth * 113];
lv_disp_draw_buf_init(&draw_buf, buf1, NULL, screenWidth * 113);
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