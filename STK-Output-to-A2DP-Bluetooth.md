I made the __[Synthesis ToolKit (SKT)](https://ccrma.stanford.edu/software/stk/fundamentals.html)__ available as [__Arduino Library__](https://github.com/pschatzmann/Arduino-STK).
 
The Synthesis ToolKit in C++ (STK) is a set of open source __audio signal processing and algorithmic synthesis__ classes written in the C++ programming language. STK was designed to facilitate rapid development of music synthesis and audio processing software, with an emphasis on cross-platform functionality, realtime control, ease of use, and educational example code.

I have demonstrated the __MIDI Bluetooth__ functionality where we can receive MIDI messages over BLE in [one of my last posts](https://www.pschatzmann.ch/home/2020/09/28/the-synthesis-toolkit-skt-library-for-the-arduino-esp32-midi/). Today I will investigate if it is possible to combine this with the output of __sound to Bluetooth with A2DP__ that I have demonstrated in my [first post](https://www.pschatzmann.ch/home/2020/09/24/the-synthesis-toolkit-skt-library-for-the-arduino-esp32/).

## The Challenge

So far I have never been using __2 Bluetooth Server processes__ running __in parallel__ on a ESP32 and this is exactly what we would need: The Bluetooth Sink is starting a Bluetooth Server process for sending sound data and the MIDI BLE Server is running in another process at the same time receiving MIDI messages over BLE.


## Precondition
The functionality is working on a ESP32: I used a Node MCU ESP32 Development Board.
Make sure that you have the latest versions of following libraries installed
- [Arduino-STK](https://github.com/pschatzmann/Arduino-STK.git)
- [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP.git)
- [arduino-midi](https://github.com/pschatzmann/arduino-midi.git)


## The Sketch
We receive MIDI messages via BLE, convert them to sound and send the output to the Bluetooth Sink (e.g. Bluetooth loudspeakers). 

The sketch is surprisingly short:

```
#include "StkAll.h"
#include "ArdBtSource.h"

Clarinet clarinet(440);
Voicer voicer;
ArdMidiBleServer midi("MidiServer");
ArdBtSource btSource;

void setup() {
  Serial.begin(115200);
  Stk::setSampleRate( 44100.0 );
  voicer.addInstrument(&clarinet, 0);
  
  midi.start(voicer);

  btSource.setNVSInit(false);
  btSource.setResetBLE(false);
  btSource.start("RadioPlayer", voicer);
}

void loop() {
}

```
The Voicer is used to communicate between the two processes. It is used to handle the MIDI input by the ArdMidiBleServer and in the ArdBtSource it is used to get and process the sound data.

The startup logic of the ArdMidiBleServer and the ArdBtSource were indeed not compatible. Therfore I added some switches so that we can deactivate the disturbing functionality: setNVSInit(false) is makeing sure that we do not reset the NVS and setResetBLE(false) is making sure that we do not deactivate the BLE MIDI functionality that we have just started before...


## The Testing Environment
I thought that it might be helpful to know how I tested this functionality on my old McBook Air.

Unfortunately my old hardware does not show any BLE devices in the list of Bluetooth devices. I installed [BlueSee](https://apps.apple.com/us/app/bluesee-ble-debugger/id1336679524?mt=12) where they are showing up properly and it is possible to connect from there!

In order to generate the Midi Messages I used [Pocket MIDI](https://apps.apple.com/us/app/pocket-midi/id1260936756?mt=12) which is the perfect tool to use if you want to monitor inbound MIDI messages and generate MIDI message for any selected output device. Both are available for free in the [Apple App Store](https://www.apple.com/app-store/).

## Conclusion

I think it is pretty __impressive__ that it is possible to define a synthesizer that receives MIDI messages via BLE and sends the output to a Bluetooth Speaker in just with a few lines of code on a cheap 5 USD device...
