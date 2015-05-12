Welcome to the TMS-fMRI wiki!

## Some Relevant Information Pertaining to TMS and MRI Scanner Synchronization

We have built a synchronization system that allows one to synchronize the MRI scanner EPI sequence acquisition with the MagVenture TMS unit units delivery of its biphasic magnetic field pulse. The hard real-time synchronization accuracy is better than 1 microseconds. Briefly (more details and code to follow), the system uses a microcontroller to detect (via a hardware interrupt) the TTL signal sent by the MRI scanner. At user prescribed times (relative to the detected TTL pulse) the microcontroller sends a 10 microsecond triggering signal to the MagVenture TMS system. The TMS system then outputs a single TMS pulse.

Here is some information pertaining to timing of events and delays in the TMS system from Magventure and the Siemens scanner (3T Trio running the ep2d_neuro sequence). Additional information pertaining to installing supporting software and the microcontroller can be found in the code section of the TMS-fMRI GitHub repository.

### Relevant MagVenture TMS Timing Numbers
Timings were measured using a MagVenture MagProbe (with BNC connector) and a BK Precision 4052 oscilloscope.

- Time from the trigger being sent to the MagVenture TMS (on trig-in port) to leading edge of TMS pulse: ~75 micro seconds.

- Length of TMS pulse: ~215 micro seconds

### Relevant ep2d_neuro Sequence Timing numbers

Timings for the crusher gradients (which are not seen in the oscilloscope tracing below) were calculated using the Siemens sequence simulator (POET) which gives a precise graphical representation of the timing used in the actual sequence defined by its set of imaging parameters. 

- First crusher mid point: 4.4 ms before the center of the fat sat RF pulse. 13.9 ms before the center of the slice select RF pulse.

- Second crusher mid point: 4.4 ms after the center of the fat sat RF pulse. 5.2 ms before the center of the slice select RF pulse.

- Each crusher is of duration 3.5 ms.

- 2.5 ms between the TTL and the slice selection RF pulse. See diagram below which shows the oscilloscope screen shot of the fat sat RF, TTL, and slice select RF (from left to right).

![Oscilloscope captured pic of the fat sat RF, TTL and slice select RF (from left to right)](https://cloud.githubusercontent.com/assets/11954174/7197267/c8bf0712-e493-11e4-9781-e700c90d420f.jpg)


The sequence used to obtain these numbers was set up with a .47 ms echo spacing, TE=24 ms, 3.0 mm slices with 64x64 matrix. I also used a couple different echo spacings and a couple different TEs always with the slice thickness fixed at 3.0 mm. The results are close for each and probably within the error associated with placing my cursor on an event in the simulation screen and reading the reported times. 

### Building the Level-Shifter Circuit Board

The TTL pulse from the MRI scanner is a 5.0 volt signal whereas the Texas Instruments Hercules microcontroller board is a 3.3 volt system. Sending 5.0 volt signals to the board can destroy the input ports so we need to convert the 5.0 volt TTL to a 3.3 volt signal which will then be input to the Hercules board. Below you can find a parts list, circuit diagram and images of a level shifter booster pack that I built for this purpose.

##### Parts list

- SN74LVC245AN level shifter: This is the level-shifter integrated circuit (get a few spares)
- perf board with solder pads on one side (cut so that there are 21 holes in each direction)
- Red and green colored solid core wire (for onboard connections) and stranded wire (for connections mounted on the enclosure box.
- 2 20-pin female headers
- 1 20-pin DIP IC socket. This socket will hold the level-shifter IC. If you burn one out you can easily replace it if you use a socket.
- 4 10cm female-to-male jumper wipers (2 red, 2 green). Remove the black plastic part on the male end and carefully bend the male pin 90 degrees as can be seen in the images below.
- 1 enclosure box approximately  6.2 X 3.75 X 1.4 inches. Hammond Manufacturing makes a good one and the part number is 1598ABK.

![image 1](https://cloud.githubusercontent.com/assets/8884440/7596699/85c40582-f8a4-11e4-8739-3268ed59a013.jpg)

![image 2](https://cloud.githubusercontent.com/assets/8884440/7596701/8b569b40-f8a4-11e4-9876-87677c82ccff.jpg)

![image 3](https://cloud.githubusercontent.com/assets/8884440/7596705/94741766-f8a4-11e4-9b2e-81809d0e47e4.jpg)





