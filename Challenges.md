> **Challenges encountered.** This section covers the challenges encountered during project development and what corrective actions were taken as a result.

# Keyboard Functionality
|Challenge Encountered|Description|Solution Implemented| 
| :---| ----| ----|
|Crossing Wires|The keyboard pushbuttons were hard to access because jumper wires were sticking out from the breadboard.|The solution was to use insulated copper wires of varying length to direct the current to a separate breadboard from which jumper wires connected each pushbutton to the designated digital pin.|
|Ran Out of Ground Pins|There is about 3 GND pins in the Arduino MEGA and each of the 13 pushbuttons needed to be connected to ground.|The simple solution was to use the blue rails on the breadboards to create a general ground rail for the entire Synth to which other components would connect. Only 1 GND pin was needed for this implementation.|

# Velocity Change Functionality
|Challenge Encountered|Description|Solution Implemented| 
| :---| ----| ----|
|Photoresistor Velocity Effects Not Audible|If a pushbutton is implemented with the functionality to only play NOTE_ON and then NOTE_OFF, the varying velocity created by the photoresistor is not as audible as one would like.|The solution was to rewrite the algorithm to pulsate NOTE_ON messages when a pushbutton is in a pressed state and only send a NOTE_OFF message when the pushbutton is released. This way, the changing velocity is audible. The effect of this is shown in the [demo video](https://github.com/zhannaklimanova/Synth#synth-functionality-i-velocity-instrument-change-and-note-onnote-off).|

# Octave Range Functionality
|Challenge Encountered|Description|Solution Implemented| 
| :---| ----| ----|
|Debugging Electrical Components|During algorithm testing, oftentimes, electrical components were the sole reason of bugs and poor performance.|Learning to use a voltmeter to test the current in the wires saved a lot of time troubleshooting the circuit. Faulty electrical components were found very quickly and replaced accordingly.|