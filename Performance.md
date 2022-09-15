## Overview
It is critical that you can generate all the needed samples within the indicated sample rate! The speed is also driving the __polyphonic performance__ of the instrument. If it takes longer to generate all samples then to play them, the instrument can not be used for life playing!


## Measurements

I was measuring the speed of the different instruments on an different microcontrollers. 

__Time to generate 10 sec music at 44100 samples per second__

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2//EN">

<HTML>
<TABLE CELLSPACING="0" COLS="7" BORDER="0">
	<COLGROUP WIDTH="168"></COLGROUP>
	<COLGROUP SPAN="6" WIDTH="115"></COLGROUP>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><B><I><FONT FACE="Times New Roman">Instrument</FONT></I></B></TD>
		<TD ALIGN="RIGHT"><B><I>ESP32</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>ESP32-C3</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>ESP 8266</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>RP2040</I></B></TD>
		<TD ALIGN="RIGHT"><B><I>STM32 Backpill</I></B></TD>
		<TD ALIGN="LEFT"><B><I>Unit</I></B></TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">BeeThree</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.573" SDNUM="9;">1.573</TD>
		<TD ALIGN="RIGHT" SDVAL="21.879" SDNUM="9;">21.879</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="23.163" SDNUM="9;">23.163</TD>
		<TD ALIGN="RIGHT" SDVAL="3.712" SDNUM="9;">3.712</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">BlowHole</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.835" SDNUM="9;">1.835</TD>
		<TD ALIGN="RIGHT" SDVAL="21.535" SDNUM="9;">21.535</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="23.083" SDNUM="9;">23.083</TD>
		<TD ALIGN="RIGHT" SDVAL="4.128" SDNUM="9;">4.128</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Bowed</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="3.165" SDNUM="9;">3.165</TD>
		<TD ALIGN="RIGHT" SDVAL="58.744" SDNUM="9;">58.744</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="30.654" SDNUM="9;">30.654</TD>
		<TD ALIGN="RIGHT" SDVAL="6.116" SDNUM="9;">6.116</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Clarinet</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.3" SDNUM="9;">1.3</TD>
		<TD ALIGN="RIGHT" SDVAL="12.136" SDNUM="9;">12.136</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="16.276" SDNUM="9;">16.276</TD>
		<TD ALIGN="RIGHT" SDVAL="2.479" SDNUM="9;">2.479</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Drummer</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.121" SDNUM="9;">0.121</TD>
		<TD ALIGN="RIGHT" SDVAL="0.344" SDNUM="9;">0.344</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="1.305" SDNUM="9;">1.305</TD>
		<TD ALIGN="RIGHT">n/a</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Flute</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.49" SDNUM="9;">1.49</TD>
		<TD ALIGN="RIGHT" SDVAL="16.677" SDNUM="9;">16.677</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="16.9" SDNUM="9;">16.9</TD>
		<TD ALIGN="RIGHT" SDVAL="3.08" SDNUM="9;">3.08</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Rhodey</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.888" SDNUM="9;">1.888</TD>
		<TD ALIGN="RIGHT" SDVAL="25.778" SDNUM="9;">25.778</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="29.701" SDNUM="9;">29.701</TD>
		<TD ALIGN="RIGHT" SDVAL="4.364" SDNUM="9;">4.364</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">TubeBell</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.952" SDNUM="9;">1.952</TD>
		<TD ALIGN="RIGHT" SDVAL="26.771" SDNUM="9;">26.771</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="29.212" SDNUM="9;">29.212</TD>
		<TD ALIGN="RIGHT" SDVAL="4.415" SDNUM="9;">4.415</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Mandolin</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.117" SDNUM="9;">1.117</TD>
		<TD ALIGN="RIGHT" SDVAL="12.492" SDNUM="9;">12.492</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="14.021" SDNUM="9;">14.021</TD>
		<TD ALIGN="RIGHT" SDVAL="2.484" SDNUM="9;">2.484</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">ModalBar</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.693" SDNUM="9;">0.693</TD>
		<TD ALIGN="RIGHT" SDVAL="15.697" SDNUM="9;">15.697</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="18.684" SDNUM="9;">18.684</TD>
		<TD ALIGN="RIGHT" SDVAL="1.89" SDNUM="9;">1.89</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Moog</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.983" SDNUM="9;">0.983</TD>
		<TD ALIGN="RIGHT" SDVAL="14.303" SDNUM="9;">14.303</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="17.808" SDNUM="9;">17.808</TD>
		<TD ALIGN="RIGHT" SDVAL="2.208" SDNUM="9;">2.208</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Plucked</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.252" SDNUM="9;">0.252</TD>
		<TD ALIGN="RIGHT" SDVAL="3.866" SDNUM="9;">3.866</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="4.591" SDNUM="9;">4.591</TD>
		<TD ALIGN="RIGHT" SDVAL="0.607" SDNUM="9;">0.607</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Saxofony</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.443" SDNUM="9;">1.443</TD>
		<TD ALIGN="RIGHT" SDVAL="14.23" SDNUM="9;">14.23</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="14.881" SDNUM="9;">14.881</TD>
		<TD ALIGN="RIGHT" SDVAL="2.892" SDNUM="9;">2.892</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Shakers</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.129" SDNUM="9;">0.129</TD>
		<TD ALIGN="RIGHT" SDVAL="0.376" SDNUM="9;">0.376</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="1.831" SDNUM="9;">1.831</TD>
		<TD ALIGN="RIGHT" SDVAL="0.329" SDNUM="9;">0.329</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Sitar</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.101" SDNUM="9;">1.101</TD>
		<TD ALIGN="RIGHT" SDVAL="7.002" SDNUM="9;">7.002</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="9.007" SDNUM="9;">9.007</TD>
		<TD ALIGN="RIGHT" SDVAL="2.144" SDNUM="9;">2.144</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">StifKarp</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.698" SDNUM="9;">0.698</TD>
		<TD ALIGN="RIGHT" SDVAL="18.802" SDNUM="9;">18.802</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="19.343" SDNUM="9;">19.343</TD>
		<TD ALIGN="RIGHT" SDVAL="1.982" SDNUM="9;">1.982</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">TubeBell</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.952" SDNUM="9;">1.952</TD>
		<TD ALIGN="RIGHT" SDVAL="26.77" SDNUM="9;">26.77</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="29.212" SDNUM="9;">29.212</TD>
		<TD ALIGN="RIGHT" SDVAL="4.415" SDNUM="9;">4.415</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Wurley</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.88" SDNUM="9;">1.88</TD>
		<TD ALIGN="RIGHT" SDVAL="25.657" SDNUM="9;">25.657</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="28.033" SDNUM="9;">28.033</TD>
		<TD ALIGN="RIGHT" SDVAL="4.353" SDNUM="9;">4.353</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">BlowBotl</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.279" SDNUM="9;">1.279</TD>
		<TD ALIGN="RIGHT" SDVAL="17.511" SDNUM="9;">17.511</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="16.074" SDNUM="9;">16.074</TD>
		<TD ALIGN="RIGHT" SDVAL="2.509" SDNUM="9;">2.509</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Brass</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.509" SDNUM="9;">0.509</TD>
		<TD ALIGN="RIGHT" SDVAL="14.625" SDNUM="9;">14.625</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="13.913" SDNUM="9;">13.913</TD>
		<TD ALIGN="RIGHT" SDVAL="1.269" SDNUM="9;">1.269</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">FMVoices</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="6.914" SDNUM="9;">6.914</TD>
		<TD ALIGN="RIGHT" SDVAL="39.772" SDNUM="9;">39.772</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="47.647" SDNUM="9;">47.647</TD>
		<TD ALIGN="RIGHT" SDVAL="13.243" SDNUM="9;">13.243</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">PercFlut</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="6.74" SDNUM="9;">6.74</TD>
		<TD ALIGN="RIGHT" SDVAL="42.242" SDNUM="9;">42.242</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="44.649" SDNUM="9;">44.649</TD>
		<TD ALIGN="RIGHT" SDVAL="12.902" SDNUM="9;">12.902</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">HevyMetl</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="6.517" SDNUM="9;">6.517</TD>
		<TD ALIGN="RIGHT" SDVAL="41.42" SDNUM="9;">41.42</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="39.268" SDNUM="9;">39.268</TD>
		<TD ALIGN="RIGHT" SDVAL="12.439" SDNUM="9;">12.439</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Recorder</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="30.56" SDNUM="9;">30.56</TD>
		<TD ALIGN="RIGHT" SDVAL="125.949" SDNUM="9;">125.949</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="100.836" SDNUM="9;">100.836</TD>
		<TD ALIGN="RIGHT" SDVAL="24.001" SDNUM="9;">24.001</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Resonate</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="0.989" SDNUM="9;">0.989</TD>
		<TD ALIGN="RIGHT" SDVAL="5.753" SDNUM="9;">5.753</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="6.491" SDNUM="9;">6.491</TD>
		<TD ALIGN="RIGHT" SDVAL="1.883" SDNUM="9;">1.883</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Simple</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="1.33" SDNUM="9;">1.33</TD>
		<TD ALIGN="RIGHT" SDVAL="12.211" SDNUM="9;">12.211</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="12.424" SDNUM="9;">12.424</TD>
		<TD ALIGN="RIGHT" SDVAL="3.125" SDNUM="9;">3.125</TD>
		<TD ALIGN="LEFT">sec</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT"><FONT FACE="Times New Roman">Whistle</FONT></TD>
		<TD ALIGN="RIGHT" SDVAL="6.838" SDNUM="9;">6.838</TD>
		<TD ALIGN="RIGHT" SDVAL="96.064" SDNUM="9;">96.064</TD>
		<TD ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT" SDVAL="49.493" SDNUM="9;">49.493</TD>
		<TD ALIGN="RIGHT" SDVAL="25.383" SDNUM="9;">25.383</TD>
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



