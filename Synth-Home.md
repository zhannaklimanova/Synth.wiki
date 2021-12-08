> This wiki hosts the documentation and report for the Synth project.


# Project Description

The Synth is an Arduino implementation of a physical MIDI synthesizer instrument. It features a piano-like keyboard made of styrofoam-covered buttons, a photoresistor for changing the note velocity, a potentiometer for varying the instrument timbre, and seven pushbuttons to temporarily shift the octave range of the thirteen keys. 

The project idea was motivated by existing physical synthesizers and the [virtual midi piano keyboard (VMPK)](https://vmpk.sourceforge.io/) that are used to send and receive MIDI messages between devices. The plan was to create a simplified version of the existing tools by using electronic components, the MIDI message protocol, Arduino programming, and the software [Max](https://cycling74.com/downloads). Electronic components such as pushbuttons, potentiometer, and the photoresistor are used to implement the hardware interface of the project. The MIDI  protocol is incorporated in the Arduino code and is used to send messages to the serial port. The Max patch retrieves the MIDI message bytes from the serial port and sends them to a virtual synthesizer internal to the operating system. <br>

[Synth Demo Part I: velocity, instrument change, and NOTE-ON/NOTE-OFF](https://github.com/zhannaklimanova/Synth/blob/main/README.md#synth-functionality-i-velocity-instrument-change-and-note-onnote-off) <br>
[Synth Demo Part II: octave range](https://github.com/zhannaklimanova/Synth/blob/main/README.md#synth-functionality-ii-octave-range) <br>

<img width="885" alt="Screen Shot 2021-12-07 at 14 03 39" src="https://user-images.githubusercontent.com/59708333/145090312-7bbe1df5-44f5-41e0-b8c1-4f58c0670475.png"><br>
![Screenshot 2021-12-08 045715](https://user-images.githubusercontent.com/59708333/145150725-31d19e8c-5ed3-40f7-a8f9-acb61ef8d6d3.png)<br>
