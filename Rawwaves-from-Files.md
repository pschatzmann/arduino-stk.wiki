This library uses some prerecorded sounds that can be found in the [rawwaves](https://github.com/pschatzmann/Arduino-STK/tree/v1.1.1/rawwaves) directory. 

By default these sounds are loaded from __progmem__ and there is no need for any files.
You can however still use the file based approach e.g. on an ESP32:

## Instructions

 - Make sure that files are stored on SD in the __/rawwaves__ directory
 - In __ArdConfig.h__ make sure that we used __#define STK_USE_FILES__. In PlatformIO this can be handled more elegantly!
 - Initialize SDMMC in the setup()
```
  if(!SD_MMC.begin("/sdcard", true)){    // 1-bit mode
    LOGE("Could not open SD_MMC");
    return;
  }
```
  - Double check that the generated file names are __prefixed with "/sdcard/rawwaves/"__
  - If you use an __AudioKit__: all switches must be switched on

__WARNING:__ Please note that you can only load information from files after the SD_MMC.begin() has been executed: Therefore __you can't define Instruments that rely on files as global variables__!

## Example

- [Example Arduino Sketch](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-stk/streams-stk_files-audiokit/streams-stk_files-audiokit.ino).
