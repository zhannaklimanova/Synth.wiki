> **Synth project outline.** This section contains a detailed description of the Synth project. 

# Project Description

The Synth is an Arduino implementation of a physical MIDI synthesizer instrument. It features a piano-like keyboard made of styrofoam-covered pushbuttons, a photoresistor for changing the note velocity, a potentiometer for varying the instrument timbre, and seven pushbuttons for temporarily changing the octave range of the thirteen keys. 

The project idea was motivated by existing physical synthesizers and the [virtual midi piano keyboard (VMPK)](https://vmpk.sourceforge.io/) that are used to send and receive MIDI messages between devices. The plan was to create a simplified version of the existing tools by using electronic components, the MIDI message protocol, Arduino programming, and the software [Max](https://cycling74.com/downloads). Electronic components such as pushbuttons, potentiometer, and the photoresistor are used to implement the hardware interface of the project. The MIDI  protocol is incorporated in the Arduino code and is used to send messages to the serial port. The Max patch is used to retrieve the MIDI message bytes from the serial port and send them to a virtual synthesizer internal to the operating system. <br>

[Synth Demo Part I: velocity, instrument change, and NOTE-ON/NOTE-OFF](https://github.com/zhannaklimanova/Synth/blob/main/README.md#demo-of-the-synth-functionality-velocity-instrument-change-and-note-onnote-off) <br>
[Synth Demo Part II: octave range](https://github.com/zhannaklimanova/Synth/blob/main/README.md#demo-of-the-synth-functionality-octave-range) <br>

<img width="885" alt="Screen Shot 2021-12-07 at 14 03 39" src="https://user-images.githubusercontent.com/59708333/145090312-7bbe1df5-44f5-41e0-b8c1-4f58c0670475.png"><br>

# Synth Features
## Keyboard 
![image](https://user-images.githubusercontent.com/59708333/145098978-bffde58c-95e8-4786-872e-36f6ebf8b18c.png) <br>


## Velocity Change
![image](https://user-images.githubusercontent.com/59708333/145099856-929841ff-59b5-44e0-8ede-2dac7bd4d312.png) <br>
## Program Change - Instrument
![image](https://user-images.githubusercontent.com/59708333/145099787-ce558216-c6bc-46b5-87bf-e28bc40266c6.png) <br>
## Octave Range 
<img width="353" alt="Screen Shot 2021-12-07 at 15 13 21" src="https://user-images.githubusercontent.com/59708333/145099566-a3a1b929-24ae-4c69-875d-0e53376721f1.png"> <br>


