# Equivalence Tests

This page discusses the equivalence tests that were carried out after the conversion of the code base from VB to C#.
On analyzing the provided VB code base, the program successfully compiles and runs.

The main features that successfully works are as follows,

* Splash Screen animations and sound
* Main menu buttons and links to respective screens
* Gameplay launch
* Quit button

However the program consisted of a number of bugs that were evident. 

* Ship deployment has an offset
* Shuffle function fails occasionally
* The splash animations are too fast
* The explosion animations do not work
* The game modes are inconsistant
* Game crashes if the AI wins

On conversion to C#, the program was well converted with minimal changes to the functionality and the bugs.
However after the conversion, the splash animations are * much slower and visible.
