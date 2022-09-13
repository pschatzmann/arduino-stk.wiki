## Overview
It is critical that you can generate all the needed samples within the indicated sample rate! The speed is also driving the __polyphonic performance__ of the instrument. If it takes longer to generate all samples then to play them, the instrument can not be used for life playing!


## ESP32

I was measuring the speed of the different instruments on an different microcontrollers. 

__Time for 10 sec music at 44100 samples per second__

- BeeThree: 3.563000 sec
- BlowHole: 2.117000 sec
- Bowed: 17.748000 sec
- Clarinet: 1.588000 sec
- Drummer: 0.114000 sec
- Flute: 1.969000 sec
- Rhodey: 4.178000 sec
- TubeBell: 4.348000 sec
- Mandolin: 1.102000 sec
- ModalBar: 0.677000 sec
- Moog: 1.170000 sec
- Plucked: 0.235000 sec
- Saxofony: 1.730000 sec
- Shakers: 0.111000 sec
- Sitar: 1.206000 sec
- StifKarp: 0.683000 sec
- TubeBell: 4.349000 sec
- Wurley: 4.154000 sec
- BlowBotl: 2.782000 sec
- Brass: 1.637000 sec
- FMVoices: 9.865000 sec
- PercFlut: 11.777000 sec
- HevyMetl: 11.351000 sec
- Recorder: 53.974000 sec
- Resonate: 0.972000 sec
- Simple: 2.000000 sec
- Whistle: 37.664000 sec

## Arduino Sketch

The [Instrument Performance Sketch](https://github.com/pschatzmann/Arduino-STK/blob/master/examples/PerformanceInstruments/PerformanceInstruments.ino) can be found on github.



