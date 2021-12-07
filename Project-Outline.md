> **Synth project outline.** This section contains a detailed description of the Synth project. 

# Project Description

The Synth is an Arduino implementation of a physical MIDI synthesizer instrument. It features a piano-like keyboard made of styrofoam-covered buttons, a photoresistor for changing the note velocity, a potentiometer for varying the instrument timbre, and seven pushbuttons to temporarily shift the octave range of the thirteen keys. 

The project idea was motivated by existing physical synthesizers and the [virtual midi piano keyboard (VMPK)](https://vmpk.sourceforge.io/) that are used to send and receive MIDI messages between devices. The plan was to create a simplified version of the existing tools by using electronic components, the MIDI message protocol, Arduino programming, and the software [Max](https://cycling74.com/downloads). Electronic components such as pushbuttons, potentiometer, and the photoresistor are used to implement the hardware interface of the project. The MIDI  protocol is incorporated in the Arduino code and is used to send messages to the serial port. The Max patch is used to retrieve the MIDI message bytes from the serial port and send them to a virtual synthesizer internal to the operating system. <br>

[Synth Demo Part I: velocity, instrument change, and NOTE-ON/NOTE-OFF](https://github.com/zhannaklimanova/Synth/blob/main/README.md#demo-of-the-synth-functionality-velocity-instrument-change-and-note-onnote-off) <br>
[Synth Demo Part II: octave range](https://github.com/zhannaklimanova/Synth/blob/main/README.md#demo-of-the-synth-functionality-octave-range) <br>

<img width="885" alt="Screen Shot 2021-12-07 at 14 03 39" src="https://user-images.githubusercontent.com/59708333/145090312-7bbe1df5-44f5-41e0-b8c1-4f58c0670475.png"><br>

# Synth Features
## Keyboard 
The keyboard part of the Synth is implemented with pushbuttons, where each is mapped to a [default 4th octave note frequency](https://github.com/zhannaklimanova/Synth/wiki/Project-Outline/_edit#key-mappings) - C4 is corresponds to the leftmost white key and C5 corresponds to the rightmost white key. The pushbuttons were topped with a 4mm-width styrofoam block to increase the surface area and comfort of the button, as well as to imitate a real synthesizer keyboard. The tradeoff with using styrofoam was that the snapping noise that occurs when pressing a pushbutton was amplified.

Each of the buttons is connected to an Arduino pin with copper wires. To ensure the usability of the keyboard interface, the copper wires had to be manually measured, cut, and connected very close to the breadboard. Some wires ended up overlapping, so it was necessary to insulate them with rubber tubes to isolate the current flow. Additionally, it was also possible to exclude the use of individual resistors with each pushbutton and instead make use of the provided Arduino pull-up resistor. A pull-up resistor is initialized with the following code: `pinMode(pinNumber, INPUT_PULLUP)`. <br>

When a pushbutton is pressed, a NOTE-ON MIDI message is sent with the corresponding status byte = 144, data byte 1 = MIDI note number, data byte 2 = note velocity. When a pushbutton is released, a NOTE-OFF MIDI message is sent with the corresponding status byte = 128, data byte 1 = MIDI note number, data byte 2 = 0. Both messages are transferred on channel 0. 


### Key Mappings
|Note Name|MIDI Number|Frequency| 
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
![image](https://user-images.githubusercontent.com/59708333/145099856-929841ff-59b5-44e0-8ede-2dac7bd4d312.png) <br>
## Program Change - Instrument
![image](https://user-images.githubusercontent.com/59708333/145099787-ce558216-c6bc-46b5-87bf-e28bc40266c6.png) <br>
## Octave Range 
<img width="353" alt="Screen Shot 2021-12-07 at 15 13 21" src="https://user-images.githubusercontent.com/59708333/145099566-a3a1b929-24ae-4c69-875d-0e53376721f1.png"> <br>


