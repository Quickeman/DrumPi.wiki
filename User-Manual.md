Welcome to the DrumPi user manual! Here you can find instructions on how to use the DrumPi application.

## Starting and stopping the DrumPi application

To start the DrumPi, enter:
```
./DrumPi
```
in a terminal from the DrumPi directory.

To exit the application, press ESC or CTRL-C.

When first started, the DrumPi defaults to PERFORMANCE MODE.

To switch between PERFORMANCE and SEQUENCER MODE, press the M key.

## Performance Mode

In this mode, the user may use the DrumPi as a live performance drum machine.
```
KEY		ACTION
A		Play drum 1
S		Play drum 2
D		Play drum 3
F		Play drum 4
J		Play drum 5
K		Play drum 6
L		Play drum 7
;		Play drum 8
```

## Sequencer Mode

In this mode, the user can set up a 16 beat sequence that plays in a loop.  

- When this mode is first entered, the display will default to page 1 (beats 1-8) for drum 1.  
- Switch between page 1 (beats 1-8) and page 2 (beats 9-16) by pressing TAB.  
- Select the drum you wish to add to the sequence by pressing the corresponding drum key. The display will update to show the current sequence for the selected drum.  
- Pressing 1-8 will cause that drum to trigger on beat 1-8 when page 1 is displayed or beat 9-16 when page 2 is displayed.  
- Playback can be started or stopped by pressing SPACEBAR.
```
KEY		ACTION
A,S,D,F,J,K,L,;	Select drum
1-8		Toggle whether drum sound triggers on the beat selected
		When page 1 is displayed, will toggle beats 1-8
		When page 2 is displayed, will toggle beats 9-16
TAB		Switch between displaying page 1 (beats 1-8) and page 2 (beats 9-16)
SPACE		Start/stop sequence playback	
```

## Changing the Sequencer Tempo

The sequencer playback tempo can be increased or decreased by entering SET TEMPO MODE, using the T key.  
This mode can only be entered from SEQUENCER MODE.
```
KEY		ACTION
.		Increase tempo
,		Decrease tempo
T		Exit SET TEMPO MODE, return to SEQUENCER MODE
BACKSPACE	Exit SET TEMPO MODE, return to SEQUENCER MODE
```

## Volume Controls

To increase or decrease the master volume, use the . and , keys respectively.

The user can alter the volume of each individual drum by entering SET DRUM VOLUME MODE, using the V key.
```
KEY		ACTION
.		Increase volume of selected drum
,		Decrease volume of selected drum
A		Switch selected drum to drum 1
S		Switch selected drum to drum 2
D		Switch selected drum to drum 3
F		Switch selected drum to drum 4
J		Switch selected drum to drum 5
K		Switch selected drum to drum 6
L		Switch selected drum to drum 7
;		Switch selected drum to drum 8
Z		Toggle whether the drum sound plays when increasing or decreasing the selected drum's volume
V		Exit SET DRUM VOLUME MODE
BACKSPACE	Exit SET DRUM VOLUME MODE
```

## Drum Banks

The user can switch between different drum sample banks by entering DRUM BANK MODE, using the B key.  
For more information about drum banks, see the README in the audio directory.  
```
KEY		ACTION
.		Cycle up through drum banks
,		Cycle down through drum banks
B		Exit DRUM BANK MODE	
BACKSPACE	Exit DRUM BANK MODE
```
