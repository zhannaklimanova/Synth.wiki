> **Synth project outline.** This section contains a detailed description of the Synth project. 

# Project Description

The Synth is an Arduino implementation of a physical MIDI synthesizer instrument. It features a piano-like keyboard made of styrofoam-covered buttons, a photoresistor for changing the note velocity, a potentiometer for varying the instrument timbre, and seven pushbuttons to temporarily shift the octave range of the thirteen keys. 

The project idea was motivated by existing physical synthesizers and the [virtual midi piano keyboard (VMPK)](https://vmpk.sourceforge.io/) that are used to send and receive MIDI messages between devices. The plan was to create a simplified version of the existing tools by using electronic components, the MIDI message protocol, Arduino programming, and the software [Max](https://cycling74.com/downloads). Electronic components such as pushbuttons, potentiometer, and the photoresistor are used to implement the hardware interface of the project. The MIDI  protocol is incorporated in the Arduino code and is used to send messages to the serial port. The Max patch is used to retrieve the MIDI message bytes from the serial port and send them to a virtual synthesizer internal to the operating system. <br>

[Synth Demo Part I: velocity, instrument change, and NOTE-ON/NOTE-OFF](https://github.com/zhannaklimanova/Synth/blob/main/README.md#demo-of-the-synth-functionality-velocity-instrument-change-and-note-onnote-off) <br>
[Synth Demo Part II: octave range](https://github.com/zhannaklimanova/Synth/blob/main/README.md#demo-of-the-synth-functionality-octave-range) <br>

<img width="885" alt="Screen Shot 2021-12-07 at 14 03 39" src="https://user-images.githubusercontent.com/59708333/145090312-7bbe1df5-44f5-41e0-b8c1-4f58c0670475.png"><br>

# Synth Features
## Keyboard 
The keyboard part of the Synth is implemented with 13 pushbuttons, where each is mapped to a [default 4th octave note frequency](https://github.com/zhannaklimanova/Synth/wiki/Project-Outline/_edit#key-mappings) - C4 is corresponds to the leftmost white key and C5 corresponds to the rightmost white key. The pushbuttons were topped with a 4mm-width styrofoam block to increase the surface area and comfort of the button, as well as to imitate a real synthesizer keyboard. The tradeoff with using styrofoam was that the snapping noise that occurs when pressing a pushbutton was amplified.

Each of the buttons is connected to an Arduino pin with copper wires. To ensure the usability of the keyboard interface, the copper wires had to be manually measured, cut, and connected very close to the breadboard. Some wires ended up overlapping, so it was necessary to insulate them with rubber tubes to isolate the current flow. Additionally, it was also possible to exclude the use of individual resistors with each pushbutton and instead make use of the provided Arduino pull-up resistor. A pull-up resistor is initialized with the following code: `pinMode(pinNumber, INPUT_PULLUP)`. <br>

When a pushbutton is pressed, a NOTE-ON MIDI message is sent with the corresponding status byte = 144, data byte 1 = MIDI note number, data byte 2 = note velocity. When a pushbutton is released, a NOTE-OFF MIDI message is sent with the corresponding status byte = 128, data byte 1 = MIDI note number, data byte 2 = 0. Both messages are transferred on channel 0 and a single pushbutton press/release will trigger one NOTE-ON and one NOTE-OFF message. If a pushbutton is pressed and held in a depressed, NOTE-ON messages are sent as pulsating beats. This unique functionality was implemented deliberately to demonstrate the continuous [velocity change](https://github.com/zhannaklimanova/Synth/wiki/Project-Outline/_edit#velocity-change) when varying the light input to the photoresistor. 

### Key Mappings
|Note Name|MIDI Number|Frequency (Hz)| 
| :---| ----| ----|
|C4|60|261.63|
|Db4|61|277.18|
|D4|62|293.66|
|Eb4|63|311.13|
|E4|64|329.63|
|F4|65|349.23|
|Gb4|66|369.99|
|G4|67|392.00|
|Ab4|68|415.30|
|A4|69|440.00|
|Bb4|70|466.16|
|B4|71|493.88|
|C5|72|523.25|
<br> 

![image](https://user-images.githubusercontent.com/59708333/145098978-bffde58c-95e8-4786-872e-36f6ebf8b18c.png) 
![image](https://user-images.githubusercontent.com/59708333/145109823-36cec6d3-3b20-43d5-9989-a77a66d07098.png) <br>


## Velocity Change
The velocity change functionality is implemented with a photoresistor, whose values are increased with more light and decreased with less light. To ensure full opacity, a piece of nontransparent styrofoam was glued to the finger and used to cover/uncover the photoresistor. The collected photoresistor velocity value corresponds to the second data byte of a NOTE-ON message, which is composed of 7 bits and can therefore be in the range of values [0, 127]; where 127 corresponds to the loudest NOTE-ON message being sent and 0 corresponds to the quietest NOTE-ON message being sent (in fact, 0 signifies that no sound would be sent at all - which would occur in the darkest environment). To ensure that the Synth would make sound in any surroundings, the minimum velocity threshold was increased from 0 to 35; the range in the official program is therefore [35, 127]. 

To get a full understanding of the maximum and minimum allowed values of the photoresistor, as well as how these values should be converted to the permitted MIDI data byte size, sensor characterization was performed during the first stages of project development. The detailed results can be found in the [component characterization](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#photoresistor) section of the wiki. <br>

![image](https://user-images.githubusercontent.com/59708333/145115398-3c5da80f-9ad6-48ee-a212-b58e0eae9209.png) 
![image](https://user-images.githubusercontent.com/59708333/145099856-929841ff-59b5-44e0-8ede-2dac7bd4d312.png) <br>

## Program Change - Instrument
The program change functionality is implemented with a potentiometer. Much like the photoresistor, the allowed MIDI data byte range for the potentiometer is in the range [0, 127]. Each integer in this range corresponds to a MIDI instrument. Varying the potentiometer knob would therefore change the timbre of the MIDI message being sent. An instrument-change instruction is sent as a MIDI program change message with the corresponding status byte = 192 and data byte = value in the range [0.127]. The full range of instruments that can be represented with the values 0 to 127 can be found [here](https://www.recordingblogs.com/wiki/midi-program-change-message). Since all program change messages are sent on channel 0, the list of 128 percussion instrument cannot be obtained as they are only accessible through channel 10.

To get a full understanding of the maximum and minimum allowed values of the potentiometer, as well as how these values should be converted to the permitted MIDI data byte size, sensor characterization was performed during the first stages of project development. The detailed results can be found in the [component characterization](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#potentiometer) section of the wiki. <br>

![image](https://user-images.githubusercontent.com/59708333/145099787-ce558216-c6bc-46b5-87bf-e28bc40266c6.png) <br>

## Octave Range 
The [octave range](https://github.com/zhannaklimanova/Synth/wiki/Project-Outline/_edit#octaves) functionality is implemented with 7 pushbuttons. Each pushbutton can be pressed to temporarily change the octave range of the 13 keys. As soon as an octave-change pushbutton is released, the 13 keys resume their [default key mapped 4th octave range](https://github.com/zhannaklimanova/Synth/wiki/Project-Outline/_edit#key-mappings). The relative positioning of the octave-change pushbuttons and the 13 keyboard keys is such that the left hand can control the octave while the right hand can play the keys. <br>

### Octaves
|Octave Number|Minimum Frequency (Hz)| Maximum Frequency (Hz)| 
| :---| ----| ----|
|1|32.70|65.41|
|2|65.41|130.81|
|3|130.81|261.63|
|4|261.63|523.25|
|5|523.25|1046.50|
|6|1046.50|2093.00|
|7|2093.00|4186.01|

<img width="353" alt="Screen Shot 2021-12-07 at 15 13 21" src="https://user-images.githubusercontent.com/59708333/145099566-a3a1b929-24ae-4c69-875d-0e53376721f1.png"> <br>


