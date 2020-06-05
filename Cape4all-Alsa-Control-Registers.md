## Introduction

The following table contains a list which control registers of the ADAU1761 codec can be set with which alsa controls.

Alsa has 2 names for each control, a simple mixer control name (alsa simple) and a card control name (alsa control).

alsamixer shows the simple mixer control names. amixer can use both. The alsa control names are specified by the driver as such. The simple names are derived from the control names by leaving out recognized parts of the name.

The names given in the following table need to be prepended by `"C0 "`, `"C1 "`, `"C2 "` to choose which of the codecs should be influenced.

Some alsa controls control both a left and a right channel.

### Recipies how to use amixer:

#### With simple mixer controls:
``` amixer set "simple name" -- value ```
  * value can be given as:
    * `<INT>`: directly give the value that is written into the codec's bits. Alsa will perform any necessary left shift, not you, see last section on this page.
    * `<INT>%`: Map the percentage to the range of possible hardware values
    * `<FLOAT>dB`: For volume controls, values can be given in dB
    * `off`, `mute`: mute or switch off
    * `on`: unmute or switch on
  * When an amixer simple control controls 2 channels, then
    * giving a single value sets both channels to the same value
    * 2 different values can be given as two of the above values separated by comma: `valueL,valueR`
    * Only the left value can be set by giving `valueL,` (that's valueL-comma-nothing)
    * Only the right value can be set by giving the value as `0+,valueR` (that's zero-plus-comma-valueR)
#### With card controls:
 ``` amixer cset name="control name" -- value ```
  * value can only be given as
    * `<INT>`: directly give the value that is written into the codec's bits, as above. See last section on this page about not shifting left.
    * `on`
    * `off` or `mute`
  * When an amixer card control controls 2 channels, then
    * giving a single value sets both channels to the same value
    * 2 different values can be given as two of the above values separated by comma: `valueL,valueR`
    * Only the left value can be set by giving `valueL,` (that's valueL-comma-nothing)
    * Only the right value can be set by giving the value as `,valueR` (that's nothing-comma-valueR)

#### When to use which set of controls
Using the simple alsa names is preferable when we want to set a value in dB.
Using the control names is preferable when 
* Two different alsa card control names are mapped to the same alsa simple name, so that one of these two controls cannot be set with alsa simple
* When only the right channel of a stereo control should be influenced and the `0+,valueR` specification is too unreadable.
 
## Table with Register Mappings

<table>
<tr><td>Register</td><td>adau1761.c #DEFINE</td><td>alsa simple</td><td>alsa control</td><td>C</td><td>DS name</td><td>E</td><td>mask</td></tr>
<tr><td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> </td></tr>
<tr><td>0x4000</td><td>ADAU17X1_CLOCK_CONTROL</td><td>N/A</td><td>N/A</td><td> </td><td>CLKSRC</td><td> </td><td>0x08</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>INFREQ</td><td> </td><td>0x06</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>COREN</td><td> </td><td>0x01</td></tr>
<tr><td>0x4002</td><td>N/A</td><td>N/A</td><td>N/A</td><td> </td><td>PLL Control</td><td> </td><td>N/A</td></tr>
<tr><td>0x4008</td><td>ADAU1761_DIGMIC_JACKDETECT</td><td>N/A</td><td>N/A</td><td> </td><td>JDDB</td><td> </td><td>0xC0</td></tr>
<tr><td> </td><td> </td><td>N/A*</td><td>N/A*</td><td> </td><td>JDFUNC</td><td> </td><td>0x30</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>JDPOL</td><td> </td><td>0x01</td></tr>
<tr><td>0x4009</td><td>ADAU17X1_REC_POWER_MGMT</td><td> </td><td>Capture Boost</td><td> </td><td>MXBIAS</td><td> </td><td>0x60</td></tr>
<tr><td> </td><td> </td><td> </td><td>ADC Bias</td><td> </td><td>ADCBIAS</td><td> </td><td>0x18</td></tr>
<tr><td> </td><td> </td><td> </td><td>Capture Bias</td><td> </td><td>RBIAS</td><td> </td><td>0x06</td></tr>
<tr><td>0x400a</td><td>ADAU1761_REC_MIXER_LEFT0</td><td>Input 1</td><td>Input 1 Capture Volume</td><td>1</td><td>LINPG</td><td>S</td><td>0x70</td></tr>
<tr><td> </td><td> </td><td>Input 2</td><td>Input 2 Capture Volume</td><td>1</td><td>LINNG</td><td>S</td><td>0x0E</td></tr>
<tr><td> </td><td> </td><td>(set by DAPM)</td><td>(set by DAPM)</td><td>1</td><td>MX1EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x400b</td><td>ADAU1761_REC_MIXER_LEFT1</td><td>PGA Boost</td><td>PGA Boost Capture Volume</td><td>2</td><td>LDBOOST</td><td>D</td><td>0x18</td></tr>
<tr><td> </td><td> </td><td>Aux</td><td>Aux Capture Volume</td><td>2</td><td>MX1AUXG</td><td> </td><td>0x07</td></tr>
<tr><td>0x400c</td><td>ADAU1761_REC_MIXER_RIGHT0</td><td>Input 3</td><td>Input 3 Capture Volume</td><td>1</td><td>RINPG</td><td>S</td><td>0x70</td></tr>
<tr><td> </td><td> </td><td>Input 4</td><td>Input 4 Capture Volume</td><td>1</td><td>RINNG</td><td>S</td><td>0x0E</td></tr>
<tr><td> </td><td> </td><td>(set by DAPM)</td><td>(set by DAPM)</td><td>1</td><td>MX2EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x400d</td><td>ADAU1761_REC_MIXER_RIGHT1</td><td>PGA Boost</td><td>PGA Boost Capture Volume</td><td>2</td><td>RDBOOST</td><td>D</td><td>0x18</td></tr>
<tr><td> </td><td> </td><td>Aux</td><td>Aux Capture Volume</td><td>2</td><td>MX2AUXG</td><td> </td><td>0x07</td></tr>
<tr><td>0x400e</td><td>ADAU1761_LEFT_DIFF_INPUT_VOL</td><td>""</td><td>Capture Volume</td><td>2</td><td>LDVOL</td><td>D</td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td>""</td><td>Capture Switch</td><td>2</td><td>LDMUTE</td><td>D</td><td>0x02</td></tr>
<tr><td> </td><td> </td><td>Capture Differential</td><td>Capture Differential Switch</td><td>2</td><td>LDEN</td><td>D</td><td>0x01</td></tr>
<tr><td>0x400f</td><td>ADAU1761_RIGHT_DIFF_INPUT_VOL</td><td>""</td><td>Capture Volume</td><td>2</td><td>RDVOL</td><td>D</td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td>""</td><td>Capture Switch</td><td>2</td><td>RDMUTE</td><td>D</td><td>0x02</td></tr>
<tr><td> </td><td> </td><td>Capture Differential</td><td>Capture Differential Switch</td><td>2</td><td>RDEN</td><td>D</td><td>0x01</td></tr>
<tr><td>0x4010</td><td>ADAU17X1_MICBIAS</td><td> </td><td>Mic Bias Mode</td><td> </td><td>MPERF</td><td> </td><td>0x08</td></tr>
<tr><td> </td><td> </td><td> </td><td>N/A</td><td> </td><td>MBI</td><td> </td><td>0x04</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>MBIEN</td><td> </td><td>0x01</td></tr>
<tr><td>0x4011</td><td>N/A</td><td>N/A</td><td>N/A</td><td> </td><td>ALC ctrl 0</td><td> </td><td>N/A</td></tr>
<tr><td>0x4012</td><td>N/A</td><td>N/A</td><td>N/A</td><td> </td><td>ALC ctrl 1</td><td> </td><td>N/A</td></tr>
<tr><td>0x4013</td><td>N/A</td><td>N/A</td><td>N/A</td><td> </td><td>ALC ctrl 2</td><td> </td><td>N/A</td></tr>
<tr><td>0x4014</td><td>N/A</td><td>N/A</td><td>N/A</td><td> </td><td>ALC ctrl 3</td><td> </td><td>N/A</td></tr>
<tr><td>0x4015</td><td>ADAU17X1_SERIAL_PORT0</td><td>N/A</td><td>N/A</td><td> </td><td>Serial 0</td><td> </td><td>N/A</td></tr>
<tr><td>0x4016</td><td>ADAU17X1_SERIAL_PORT1</td><td>N/A</td><td>N/A</td><td> </td><td>Serial 1</td><td> </td><td>N/A</td></tr>
<tr><td>0x4017</td><td>ADAU17X1_CONVERTER0</td><td>N/A</td><td>N/A</td><td> </td><td>Converter 0</td><td> </td><td>N/A</td></tr>
<tr><td>0x4018</td><td>ADAU17X1_CONVERTER1</td><td>N/A</td><td>N/A</td><td> </td><td>Converter 1</td><td> </td><td>N/A</td></tr>
<tr><td>0x4019</td><td>ADAU17X1_ADC_CONTROL</td><td>N/A</td><td>N/A</td><td> </td><td>ADCPOL</td><td> </td><td>0x40</td></tr>
<tr><td> </td><td> </td><td> </td><td>ADC High Pass Filter Switch</td><td> </td><td>HPF</td><td> </td><td>0x20</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>DMPOL</td><td> </td><td>0x10</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>DMSW</td><td> </td><td>0x08</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>INSEL</td><td> </td><td>0x04</td></tr>
<tr><td> </td><td> </td><td>(set by DAPM)</td><td>(set by DAPM)</td><td> </td><td>ADCEN</td><td> </td><td>0x03</td></tr>
<tr><td>0x401A</td><td>ADAU17X1_LEFT_INPUT_DIGITAL_VOL</td><td> </td><td>Digital Capture Volume</td><td>2</td><td>LADVOL</td><td> </td><td>0xFF</td></tr>
<tr><td>0x401B</td><td>ADAU17X1_RIGHT_INPUT_DIGITAL_VOL</td><td> </td><td>Digital Capture Volume</td><td>2</td><td>RADVOL</td><td> </td><td>0xFF</td></tr>
<tr><td>0x401C</td><td>ADAU1761_PLAY_MIXER_LEFT0</td><td> </td><td>Left Playback Mixer Right DAC Switch</td><td>1</td><td>MX3RM</td><td> </td><td>0x40</td></tr>
<tr><td> </td><td> </td><td> </td><td>Left Playback Mixer Left DAC Switch</td><td>1</td><td>MX3LM</td><td> </td><td>0x20</td></tr>
<tr><td> </td><td> </td><td> </td><td>Left Playback Mixer Aux Bypass Volume</td><td>1</td><td>MX3AUXG</td><td> </td><td>0x1E</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>MX3EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x401D</td><td>ADAU1761_PLAY_MIXER_LEFT1</td><td> </td><td>Left Playback Mixer Right Bypass Volume</td><td>1</td><td>MX3G2</td><td> </td><td>0xF0</td></tr>
<tr><td> </td><td> </td><td> </td><td>Left Playback Mixer Left Bypass Volume</td><td>1</td><td>MX3G1</td><td> </td><td>0x0F</td></tr>
<tr><td>0x401E</td><td>ADAU1761_PLAY_MIXER_RIGHT0</td><td> </td><td>Right Playback Mixer Right DAC Switch</td><td>1</td><td>MX4RM</td><td> </td><td>0x40</td></tr>
<tr><td> </td><td> </td><td> </td><td>Right Playback Mixer Left DAC Switch</td><td>1</td><td>MX4LM</td><td> </td><td>0x20</td></tr>
<tr><td> </td><td> </td><td> </td><td>Right Playback Mixer Aux Bypass Volume</td><td>1</td><td>MX4AUXG</td><td> </td><td>0x1E</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>MX4EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x401F</td><td>ADAU1761_PLAY_MIXER_LEFT1</td><td> </td><td>Right Playback Mixer Right Bypass Volume</td><td>1</td><td>MX4G2</td><td> </td><td>0xF0</td></tr>
<tr><td> </td><td> </td><td> </td><td>Right Playback Mixer Left Bypass Volume</td><td>1</td><td>MX4G1</td><td> </td><td>0x0F</td></tr>
<tr><td>0x4020</td><td>ADAU1761_PLAY_LR_MIXER_LEFT</td><td> </td><td>Left LR Playback Mixer Right Volume</td><td>1</td><td>MX5G4</td><td> </td><td>0x18</td></tr>
<tr><td> </td><td> </td><td> </td><td>Left LR Playback Mixer Left Volume</td><td>1</td><td>MX5G3</td><td> </td><td>0x06</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>MX5EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x4021</td><td>ADAU1761_PLAY_LR_MIXER_RIGHT</td><td> </td><td>Right LR Playback Mixer Right Volume</td><td>1</td><td>MX6G4</td><td> </td><td>0x18</td></tr>
<tr><td> </td><td> </td><td> </td><td>Right LR Playback Mixer Left Volume</td><td>1</td><td>MX6G3</td><td> </td><td>0x06</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>MX6EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x4022</td><td>ADAU1761_PLAY_MIXER_MONO</td><td>N/A*</td><td>N/A*</td><td>1</td><td>MX7</td><td> </td><td>0x06</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>MX7EN</td><td> </td><td>0x01</td></tr>
<tr><td>0x4023</td><td>ADAU1761_PLAY_HP_LEFT_VOL</td><td>Headphone</td><td>Headphone Playback Volume</td><td>2</td><td>LHPVOL</td><td> </td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td>Headphone</td><td>Headphone Playback Switch</td><td>2</td><td>LHPM</td><td> </td><td>0x02</td></tr>
<tr><td> </td><td> </td><td>automatic 1</td><td>(or-ed with HPMODE)</td><td> </td><td>HPEN</td><td> </td><td>0x01</td></tr>
<tr><td>0x4024</td><td>ADAU1761_PLAY_HP_RIGHT_VOL</td><td>Headphone</td><td>Headphone Playback Volume</td><td>2</td><td>RHPVOL</td><td> </td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td>Headphone</td><td>Headphone Playback Switch</td><td>2</td><td>RHPM</td><td> </td><td>0x02</td></tr>
<tr><td> </td><td> </td><td>automatic 1</td><td>(HPMODE: default is 1)</td><td>2</td><td>HPMODE</td><td> </td><td>0x01</td></tr>
<tr><td>0x4025</td><td>ADAU1761_PLAY_LINE_LEFT_VOL</td><td> </td><td>Lineout Playback Volume</td><td>2</td><td>LOUTVOL</td><td> </td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td> </td><td>Lineout Playback Switch</td><td>2</td><td>LOUTM</td><td> </td><td>0x02</td></tr>
<tr><td> </td><td> </td><td> </td><td>Lineout Playback HeadphoneMode</td><td>2</td><td>LOMODE</td><td> </td><td>0x01</td></tr>
<tr><td>0x4026</td><td>ADAU1761_PLAY_LINE_RIGHT_VOL</td><td> </td><td>Lineout Playback Volume</td><td>2</td><td>ROUTVOL</td><td> </td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td> </td><td>Lineout Playback Switch</td><td>2</td><td>ROUTM</td><td> </td><td>0x02</td></tr>
<tr><td> </td><td> </td><td> </td><td>Lineout Playback HeadphoneMode</td><td>2</td><td>ROMODE</td><td> </td><td>0x01</td></tr>
<tr><td>0x4027</td><td>ADAU1761_PLAY_MONO_OUTPUT_VOL</td><td> </td><td>Mono Playback Volume</td><td>1</td><td>MONOVOL</td><td> </td><td>0xFC</td></tr>
<tr><td> </td><td> </td><td> </td><td>Mono Playback Switch</td><td>1</td><td>MONOM</td><td> </td><td>0x02</td></tr>
<tr><td> </td><td> </td><td> </td><td>N/A*</td><td>2</td><td>MOMODE</td><td> </td><td>0x01</td></tr>
<tr><td>0x4028</td><td>ADAU1761_POP_CLICK_SUPPRESS</td><td>N/A</td><td>N/A</td><td> </td><td>POPMODE</td><td> </td><td>0x10</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>POPLESS</td><td> </td><td>0x08</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>ASLEW</td><td> </td><td>0x06</td></tr>
<tr><td>0x4029</td><td>ADAU17X1_PLAY_POWER_MGMT</td><td> </td><td>Headphone Bias</td><td> </td><td>HPBIAS</td><td> </td><td>0xC0</td></tr>
<tr><td> </td><td> </td><td> </td><td>DAC Bias</td><td> </td><td>DACBIAS</td><td> </td><td>0x30</td></tr>
<tr><td> </td><td> </td><td> </td><td>Playback Bias</td><td> </td><td>PBIAS</td><td> </td><td>0x0C</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>PREN</td><td> </td><td>0x02</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>PLEN</td><td> </td><td>0x01</td></tr>
<tr><td>0x402A</td><td>ADAU17X1_DAC_CONTROL0</td><td> </td><td>DAC Mono-Stereo-Mode</td><td> </td><td>DACMONO</td><td> </td><td>0xC0</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>DACPOL</td><td> </td><td>0x20</td></tr>
<tr><td> </td><td> </td><td> </td><td>Playback De-emphasis Switch</td><td> </td><td>DEMPH</td><td> </td><td>0x04</td></tr>
<tr><td> </td><td> </td><td> </td><td>(set by DAPM)</td><td> </td><td>DACEN</td><td> </td><td>0x03</td></tr>
<tr><td>0x402B</td><td>ADAU17X1_DAC_CONTROL1</td><td> </td><td>Digital Playback Volume</td><td> </td><td>LDAVOL</td><td> </td><td>0xFF</td></tr>
<tr><td>0x402C</td><td>ADAU17X1_DAC_CONTROL2</td><td> </td><td>Digital Playback Volume</td><td> </td><td>RDAVOL</td><td> </td><td>0xFF</td></tr>
<tr><td>0x402D</td><td>ADAU17X1_SERIAL_PORT_PAD</td><td>N/A</td><td>N/A</td><td> </td><td>Serial Pad</td><td> </td><td> </td></tr>
<tr><td>0x402F</td><td>ADAU17X1_CONTROL_PORT_PAD0</td><td>N/A</td><td>N/A</td><td> </td><td>Serial Pad0</td><td> </td><td> </td></tr>
<tr><td>0x4030</td><td>ADAU17X1_CONTROL_PORT_PAD1</td><td>N/A</td><td>N/A</td><td> </td><td>Serial Pad1</td><td> </td><td> </td></tr>
<tr><td>0x4031</td><td>ADAU1761_JACK_DETECT_PIN</td><td>N/A</td><td>N/A</td><td> </td><td>JDSTR</td><td> </td><td>0x20</td></tr>
<tr><td> </td><td> </td><td>N/A</td><td>N/A</td><td> </td><td>JDP</td><td> </td><td>0x0C</td></tr>
<tr><td>0x4036</td><td>ADAU1761_DEJITTER</td><td>N/A</td><td>N/A</td><td> </td><td>DEJIT</td><td> </td><td>0xFF</td></tr>
</table>

### Remarks:
* Table cell for alsa simple name is empty: I have not bothered finding out the alsa simple name. You can add it when you find it out.
* Alsa simple name is "": Use alsa simple names `C0`, `C1`, or `C2` without a space to use these.
* N/A* : The trailing asterisk means, the driver has a control for this, but does not activate it in the Cape4all configuration.
* When column C contains `2`, then this is a stereo alsa control, and the alsa control controls 2 hardware registers. Find the register for the other side by searching for the other table row with the same alsa control name.
* DS Name: name of the control in the ADAU1761 data sheet.
* E: Endedness. Some controls as intended for differential microphones (D), some are intended for single-ended microphones (S). Replace "microphones" with other sound hardware as applicable.
* Mask: unimportant, do not let this value bother you. It is the bit mask that isolates this control from the full byte. Not needed for amixer operations.
* DAPM: Dynamic Audio Power Management

## Example amixer invocations
All examples affect codec `C0`. They can be adapted to affect `C1` or `C2`.
```
# Bits 3-4 in 400b set LDBOOST, same bits in 400d set RDBOOST.  
# They allow 3 settings: mute, 0dB, 20dB. Set both to +20dB
amixer set "C0 PGA Boost" -- 20dB
# Set LDBOOST to 0dB and RDBOOST to mute
amixer set "C0 PGA Boost" -- 0dB,-999dB
# Leave LDBOOST unchanged, set RDBOOST to 20dB
amixer set "C0 PGA Boost" -- 0+,20dB
# Set both to mute
amixer set "C0 PGA Boost" -- 0,-999dB

# Bit 1 in 400e sets LDMUTE, in 400f sets RDMUTE.
# These are independent mute switches in differential paths.
# Set the left to mute, leave the right unchanged
amixer cset name="C0 Capture Switch" mute,
# Set both to mute
amixer cset name="C0 Capture Switch" mute

# Set only the right one to unmute
amixer cset name="C0 Capture Switch" ,on # use "on" instead of "unmute"
# or
amixer cset name="C0 Capture Switch" ,1
```
## Example for setting an INT value without left shifting
Suppose you want to set the RINPG value of codec C2 to -3dB using the INT value method. This is your workflow:
1. Find the description of RINPG in the data sheet https://www.analog.com/media/en/technical-documentation/data-sheets/ADAU1761.pdf. It is the "Gain for a right channel single-ended input from the RINP pin, input to Mixer 2".  It is located in the 3 bits [6:4] of the register at 0x400C.
2. Find the necessary bit pattern that you need to set these bits to. The data sheet shows that -3dB corresponds to bit pattern: 100 (Set bit 6 to one, set bits 5 and 4 to zero).
3. Translate the bit pattern to an int. binary number "100" has value 4 (= `0*1 + 0*2 + 1*4`).
    * If you were the driver you would need to left shift this value 4 by four bits, so that you are actually setting Bits 4-6 and not Bits 0-2. You would also take care not to alter the values of the other bits in the same byte.
    * But when using amixer, then **you are not responsible for the left shift** nor for caring about the other bits in the same byte. The alsa driver will take care of this for you.
    * Stick to the value 4 from the bit pattern "100". Do not alter your number. Do not shift bits.
4. Find out the alsa names for RINPG by searching the table above:
    * The simple name is "Input 3". The card control name is "Input 3 Capture Volume"
    * Notice that this is is not mapped as a stereo control, but as a single-channel control: Column C of our table contains a "1".
5. Set this value with amixer set or amixer cset:
```
amixer set "C2 Input 3" -- 4
amixer cset "C2 Input 3 Capture Volume" -- 4
```
