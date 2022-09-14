## Overview
It is critical that you can generate all the needed samples within the indicated sample rate! The speed is also driving the __polyphonic performance__ of the instrument. If it takes longer to generate all samples then to play them, the instrument can not be used for life playing!


## Measurements

I was measuring the speed of the different instruments on an different microcontrollers. 

__Time to generate 10 sec music at 44100 samples per second__

<TABLE CELLSPACING="0" COLS="6" BORDER="0">
	<COLGROUP WIDTH="168"></COLGROUP>
	<COLGROUP SPAN="5" WIDTH="115"></COLGROUP>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><B><I><FONT FACE="Times New Roman">Instrument</FONT></I></B></TD>
		<TD ALIGN="RIGHT"><B><I>ESP32</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>ESP32-C3</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>RP2040</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>STM32 Backpill</I></B></TD>
		<TD ALIGN="LEFT"><B><I>Unit</I></B></TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">BeeThree</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="3.563" SDNUM="9;">3.563</TD>
		<TD ALIGN="RIGHT" SDVAL="21.879" SDNUM="9;">21.879</TD>
		<TD ALIGN="RIGHT" SDVAL="25.805" SDNUM="9;">25.805</TD>
		<TD ALIGN="RIGHT" SDVAL="7.343" SDNUM="9;">7.343</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">BlowHole</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="2.117" SDNUM="9;">2.117</TD>
		<TD ALIGN="RIGHT" SDVAL="21.535" SDNUM="9;">21.535</TD>
		<TD ALIGN="RIGHT" SDVAL="23.245" SDNUM="9;">23.245</TD>
		<TD ALIGN="RIGHT" SDVAL="4.706" SDNUM="9;">4.706</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Bowed</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="17.748" SDNUM="9;">17.748</TD>
		<TD ALIGN="RIGHT" SDVAL="58.744" SDNUM="9;">58.744</TD>
		<TD ALIGN="RIGHT" SDVAL="32.134" SDNUM="9;">32.134</TD>
		<TD ALIGN="RIGHT" SDVAL="47.184" SDNUM="9;">47.184</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Clarinet</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.588" SDNUM="9;">1.588</TD>
		<TD ALIGN="RIGHT" SDVAL="12.136" SDNUM="9;">12.136</TD>
		<TD ALIGN="RIGHT" SDVAL="12.922" SDNUM="9;">12.922</TD>
		<TD ALIGN="RIGHT" SDVAL="3.296" SDNUM="9;">3.296</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Drummer</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.114" SDNUM="9;">0.114</TD>
		<TD ALIGN="RIGHT" SDVAL="0.344" SDNUM="9;">0.344</TD>
		<TD ALIGN="RIGHT" SDVAL="0.507" SDNUM="9;">0.507</TD>
		<TD ALIGN="RIGHT">na</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Flute</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.969" SDNUM="9;">1.969</TD>
		<TD ALIGN="RIGHT" SDVAL="16.677" SDNUM="9;">16.677</TD>
		<TD ALIGN="RIGHT" SDVAL="16.884" SDNUM="9;">16.884</TD>
		<TD ALIGN="RIGHT" SDVAL="4.462" SDNUM="9;">4.462</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Rhodey</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="4.178" SDNUM="9;">4.178</TD>
		<TD ALIGN="RIGHT" SDVAL="25.778" SDNUM="9;">25.778</TD>
		<TD ALIGN="RIGHT" SDVAL="32.288" SDNUM="9;">32.288</TD>
		<TD ALIGN="RIGHT" SDVAL="8.76" SDNUM="9;">8.76</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">TubeBell</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="4.348" SDNUM="9;">4.348</TD>
		<TD ALIGN="RIGHT" SDVAL="26.771" SDNUM="9;">26.771</TD>
		<TD ALIGN="RIGHT" SDVAL="32.798" SDNUM="9;">32.798</TD>
		<TD ALIGN="RIGHT" SDVAL="8.902" SDNUM="9;">8.902</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Mandolin</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.102" SDNUM="9;">1.102</TD>
		<TD ALIGN="RIGHT" SDVAL="12.492" SDNUM="9;">12.492</TD>
		<TD ALIGN="RIGHT" SDVAL="13.205" SDNUM="9;">13.205</TD>
		<TD ALIGN="RIGHT" SDVAL="2.489" SDNUM="9;">2.489</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">ModalBar</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.677" SDNUM="9;">0.677</TD>
		<TD ALIGN="RIGHT" SDVAL="15.697" SDNUM="9;">15.697</TD>
		<TD ALIGN="RIGHT" SDVAL="17.875" SDNUM="9;">17.875</TD>
		<TD ALIGN="RIGHT" SDVAL="1.895" SDNUM="9;">1.895</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Moog</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.17" SDNUM="9;">1.17</TD>
		<TD ALIGN="RIGHT" SDVAL="14.303" SDNUM="9;">14.303</TD>
		<TD ALIGN="RIGHT" SDVAL="14.71" SDNUM="9;">14.71</TD>
		<TD ALIGN="RIGHT" SDVAL="3.035" SDNUM="9;">3.035</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Plucked</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.235" SDNUM="9;">0.235</TD>
		<TD ALIGN="RIGHT" SDVAL="3.866" SDNUM="9;">3.866</TD>
		<TD ALIGN="RIGHT" SDVAL="3.783" SDNUM="9;">3.783</TD>
		<TD ALIGN="RIGHT" SDVAL="0.608" SDNUM="9;">0.608</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Saxofony</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.73" SDNUM="9;">1.73</TD>
		<TD ALIGN="RIGHT" SDVAL="14.23" SDNUM="9;">14.23</TD>
		<TD ALIGN="RIGHT" SDVAL="21.633" SDNUM="9;">21.633</TD>
		<TD ALIGN="RIGHT" SDVAL="3.732" SDNUM="9;">3.732</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Shakers</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.111" SDNUM="9;">0.111</TD>
		<TD ALIGN="RIGHT" SDVAL="0.376" SDNUM="9;">0.376</TD>
		<TD ALIGN="RIGHT" SDVAL="0.424" SDNUM="9;">0.424</TD>
		<TD ALIGN="RIGHT" SDVAL="0.347" SDNUM="9;">0.347</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Sitar</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.206" SDNUM="9;">1.206</TD>
		<TD ALIGN="RIGHT" SDVAL="7.002" SDNUM="9;">7.002</TD>
		<TD ALIGN="RIGHT" SDVAL="7.615" SDNUM="9;">7.615</TD>
		<TD ALIGN="RIGHT" SDVAL="2.833" SDNUM="9;">2.833</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">StifKarp</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.683" SDNUM="9;">0.683</TD>
		<TD ALIGN="RIGHT" SDVAL="18.802" SDNUM="9;">18.802</TD>
		<TD ALIGN="RIGHT" SDVAL="18.049" SDNUM="9;">18.049</TD>
		<TD ALIGN="RIGHT" SDVAL="1.983" SDNUM="9;">1.983</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">TubeBell</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="4.349" SDNUM="9;">4.349</TD>
		<TD ALIGN="RIGHT" SDVAL="26.77" SDNUM="9;">26.77</TD>
		<TD ALIGN="RIGHT" SDVAL="32.798" SDNUM="9;">32.798</TD>
		<TD ALIGN="RIGHT" SDVAL="8.902" SDNUM="9;">8.902</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Wurley</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="4.154" SDNUM="9;">4.154</TD>
		<TD ALIGN="RIGHT" SDVAL="25.657" SDNUM="9;">25.657</TD>
		<TD ALIGN="RIGHT" SDVAL="32.01" SDNUM="9;">32.01</TD>
		<TD ALIGN="RIGHT" SDVAL="8.683" SDNUM="9;">8.683</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">BlowBotl</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="2.782" SDNUM="9;">2.782</TD>
		<TD ALIGN="RIGHT" SDVAL="17.511" SDNUM="9;">17.511</TD>
		<TD ALIGN="RIGHT" SDVAL="17.962" SDNUM="9;">17.962</TD>
		<TD ALIGN="RIGHT" SDVAL="5.915" SDNUM="9;">5.915</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Brass</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.637" SDNUM="9;">1.637</TD>
		<TD ALIGN="RIGHT" SDVAL="14.625" SDNUM="9;">14.625</TD>
		<TD ALIGN="RIGHT" SDVAL="15.38" SDNUM="9;">15.38</TD>
		<TD ALIGN="RIGHT" SDVAL="3.617" SDNUM="9;">3.617</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">FMVoices</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="9.865" SDNUM="9;">9.865</TD>
		<TD ALIGN="RIGHT" SDVAL="39.772" SDNUM="9;">39.772</TD>
		<TD ALIGN="RIGHT" SDVAL="45.061" SDNUM="9;">45.061</TD>
		<TD ALIGN="RIGHT" SDVAL="18.113" SDNUM="9;">18.113</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">PercFlut</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="11.777" SDNUM="9;">11.777</TD>
		<TD ALIGN="RIGHT" SDVAL="42.242" SDNUM="9;">42.242</TD>
		<TD ALIGN="RIGHT" SDVAL="47.937" SDNUM="9;">47.937</TD>
		<TD ALIGN="RIGHT" SDVAL="21.327" SDNUM="9;">21.327</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">HevyMetl</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="11.351" SDNUM="9;">11.351</TD>
		<TD ALIGN="RIGHT" SDVAL="41.42" SDNUM="9;">41.42</TD>
		<TD ALIGN="RIGHT" SDVAL="46.699" SDNUM="9;">46.699</TD>
		<TD ALIGN="RIGHT" SDVAL="20.48" SDNUM="9;">20.48</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Recorder</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="53.974" SDNUM="9;">53.974</TD>
		<TD ALIGN="RIGHT" SDVAL="125.949" SDNUM="9;">125.949</TD>
		<TD ALIGN="RIGHT" SDVAL="119.6" SDNUM="9;">119.6</TD>
		<TD ALIGN="RIGHT" SDVAL="84.332" SDNUM="9;">84.332</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Resonate</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.972" SDNUM="9;">0.972</TD>
		<TD ALIGN="RIGHT" SDVAL="5.753" SDNUM="9;">5.753</TD>
		<TD ALIGN="RIGHT" SDVAL="5.681" SDNUM="9;">5.681</TD>
		<TD ALIGN="RIGHT" SDVAL="1.885" SDNUM="9;">1.885</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Simple</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="2" SDNUM="9;">2</TD>
		<TD ALIGN="RIGHT" SDVAL="12.211" SDNUM="9;">12.211</TD>
		<TD ALIGN="RIGHT" SDVAL="12.641" SDNUM="9;">12.641</TD>
		<TD ALIGN="RIGHT" SDVAL="4.573" SDNUM="9;">4.573</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Whistle</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="37.664" SDNUM="9;">37.664</TD>
		<TD ALIGN="RIGHT" SDVAL="96.064" SDNUM="9;">96.064</TD>
		<TD ALIGN="RIGHT" SDVAL="85.35" SDNUM="9;">85.35</TD>
		<TD ALIGN="RIGHT" SDVAL="82.983" SDNUM="9;">82.983</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
</TABLE>

## Conclusions
Many instruments can be used on the __ESP32__, put we are limited in the number of polyphonic voices. 

The __ESP32-C3 RISC Processor__ and the __RP2040 are too slow__ for the selected sample rate! Reducing it down to 16000 should however enable most instruments.

I was disappointed with the performance of the __STM32 Blackpill__ which boasts of having a floating point unit! 

The library is compiling on an __ESP8266__ - however it is too slow and there is __not enough memory__ for most instruments!

## Arduino Sketch

The [Instrument Performance Sketch](https://github.com/pschatzmann/Arduino-STK/blob/master/examples/PerformanceInstruments/PerformanceInstruments.ino) can be found on github.



