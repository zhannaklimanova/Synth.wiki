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
![IMG_8751](https://user-images.githubusercontent.com/59708333/145099106-a68565ff-1784-4d25-9053-cbdb7ea20b83.JPG) <br>
## Program Change - Instrument
![IMG_8754](https://user-images.githubusercontent.com/59708333/145099079-42fed2d2-5def-44f1-935d-ba1f53e7b9e8.JPG) <br>
## Octave Range 
![IMG_8752](https://user-images.githubusercontent.com/59708333/145099036-6e462a68-4085-4c15-958e-bc07a2c2d9bd.jpg) <br>


