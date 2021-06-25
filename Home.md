Welcome to the lv_port_esp32-epaper wiki

The mission is to try LVGL with ESP32 epaper displays. We made some updates and added a parallel driver (epd_driver EPDiy) and a touch driver (L58)

After pulling this repository and it's submodules:

**git clone --recursive -j8 https://github.com/martinberlin/lv_port_esp32-epaper.git**

#### Some videos to see LVGL on parallel epaper in action

**[Proof-of-concept VIDEO](https://twitter.com/martinfasani/status/1399742301010808838)**

**[Video of LVGL sliders controlling MESH-Lamps with ESP32](https://twitter.com/martinfasani/status/1408147706120491008)**

### Repository and components branches

After that make sure that this repository is on **master** branch and that: 

components/lvgl branch: release/v7

All others should use master. Keep this main repository in **develop** branch only for untested /unestable tests.

NOTE: I commited in last update the right branches for the components. But just to make sure, I will leave the comment, since with latest v8 version of LVGL it won't work yet.

IMPORTANT: Update manually the components/lvgl/CMakeLists.txt

And add REQUIRES "CalEPD"

```
 idf_component_register(SRCS ${SOURCES}
                        INCLUDE_DIRS . src
+                       REQUIRES "CalEPD"
                        REQUIRES main)
```

Now if you want to use only parallel epapers, you can include just epdiy:

```
 idf_component_register(SRCS ${SOURCES}
                        INCLUDE_DIRS . src
+                       REQUIRES "epd_driver"
                        REQUIRES main)
```

(I call it epd_driver but of course you can link it as a submodule with epdiy or any meaningful name)
Sorry but I refuse to make a fork just to add one line!

After that make sure to run:  idf.py menuconfig

And select:

```
Component config -> E-paper driver (Both options to LILYGO 4.7 in)
Component config -> LVVGL TFT/Epaper Display -> Controller model -> EPDIY_GENERIC
Component config -> Touch controller: L58 (PINS already set as default for LILYGO EPD47)
```
Shortcut with preselected options, copy a predefined sdkconfig from config-examples folder:

>cp config-examples/parallel-1strun-sdkconfig sdkconfig

That should be all. Then there are another options to control what demo widgets you want to render. But you can experiment with those later. 

Make sure the right target is selected: 

>idf.py set-target esp32

>idf.py flash monitor



