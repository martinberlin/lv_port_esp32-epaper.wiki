Do not forget this repository has submodule components, please:

    git clone --recursive https://github.com/martinberlin/lv_port_esp32-epaper.git

FIX: Should be corrected and removed from here
Remove this component from CalEPD CMakeLists
components/CalEPD/CMakeLists.txt:87:                    REQUIRES "FT6X36-IDF"


Using epdiy v7 PCB board don't forget to set your target to the right MCU: 

    idf.py set-target esp32s3

Please all also check to speed up at maximum speed the CPU and check the optimizations recommended in the epdiy wiki section (PSRAM cache line size to 64 bytes is important)
On the latest update to this repository we've been working together with [Larry Bank](https://github.com/bitbank2/). He added his expert knowledge in optimizing for fast drawing, taking in account performance and speed, to avoid multiple partial refreshes when you use epaper displays. 

[Kaleido color update using DU mode (8 colors)](https://github.com/martinberlin/lvgl_epaper_drivers/commit/58d5febe70db18127551843c2ec440ef1d8bda77)

One of the tricks to get this working faster in epaper is to wait till the **lv_disp_flush_is_last** method returns true, meaning LVGL is done with the updates, then you can flush the whole update to the display.

NOTE: Is pending to test all this with an input method like Touch. Many other updates might come at that point so consider this a **work in progress**.

## Onto the LVGL Kconfig updates

    idf.py menuconfig 

(Top) → Component config → LVGL configuration

![LVGL configuration](https://github.com/martinberlin/lv_port_esp32-epaper/assets/2692928/9fbbaeb0-1ad6-4573-b2d9-2b54b4eb1cca)

Make sure to set: 
Maximal horizontal resolution: WIDTH of your panel
Maximal vertical resolution  : HEIGHT of your panel
Color depth to RGB232

## Select example to run

in **main/CMakeLists.txt**  epaper_demo.cpp is a good start.

```
idf_component_register(SRCS 
   #main.cpp
  epaper_demo.cpp
INCLUDE_DIRS ${LVGL_INCLUDE_DIRS}
```

Work in progress. Still pending:

- Many optimizations
- Performance tuning
- epdiy tuning and switch to work with a 1BPP framebuffer since we choose not to use GC16 mode (Only monochrome mode)