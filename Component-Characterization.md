> **Component characterization report.** This section discusses the data obtained after performing potentiometer and photoresistor component characterization.

# Photoresistor
In order to correctly implement the photoresistor in the program, it first had to be tested in a variety of lighting conditions to simulate being located in different environments. This process is called sensor characterization as the photoresistor technically functions as a light sensor. The values reported in the [table below](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#reported-photoresistor-values-under-different-lighting-conditions) correspond to the photoresistor being placed under 6 different lighting conditions and sampled at a rate of 200 ms. <br>
<br>
**Flashlight Directly Above**: placement of a flashlight directly above the photoresistor - corresponds to maximum luminosity. <br>
**Flashlight Hovering**: placement of a flashlight 4 cm above the photoresistor - correspond to a luminosity slightly below maximum.<br>
**Daylight**: photoresistor placement in sunny, indoors location - correspond to a slightly bright luminosity.<br>
**Shade**: photoresistor placement in a minimally lit, indoors location - corresponds to a nominal luminosity.<br>
**Finger Covering**: placement of a finger on top of the photoresistor - corresponds to a minimal luminosity.<br>
**Dark Fabric Covering**: placement of an opaque, black piece of cloth over the photoresistor - corresponds to the lowest luminosity.<br>

The output is summarized by the [following table](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#reported-photoresistor-values-under-different-lighting-conditions-summary). After performing sensor characterization, it was determined that the minimum and maximum values reported by the sensor would not exceed 0 and 1023 respectively. Based on these values, the formula below mapped the [0, 1023] photoresistor range to the [0, 127] NOTE_ON velocity data byte range. The photoresistor was then [tested in the same conditions](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#converted-photoresistor-values-under-different-lighting-conditions) again, but with the formula dynamically converting each value. <br>
`New_Value = ( (Old Value – Sensor_Min) / (Sensor_Max– Sensor_Min) ) * (MIDI_Max – MIDI_Min) + MIDI_Min` <br>

The [summarized values](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#converted-photoresistor-values-under-different-lighting-conditions-summary) demonstrate that under the **Shade** conditions, the reported velocity would be quite low. A velocity in the 20-35 range is not very audible and given that the **Shade** condition is most commonly encountered indoors (which is where the Synth will spend most of its time) the photoresistor range would not be exploited very well. A decision was then made to raise the MIDI_Min velocity from 0 to 35 to ensure that the Synth would work in any luminosity and be able to display the functionality of the velocity-varying photoresistor.

## Reported Photoresistor Values Under Different Lighting Conditions
|Flashlight Directly Above| Flashlight Hovering|Daylight|Shade|	Finger Covering|Dark Fabric Covering|
| :---| ----| ----| ----| ----| ----|
|899|	806|	619|	330|	201|	3
|900|	802|	622|	326|	200|	3
|899|	803|	629|	322|	199|	3
|898|	802|	639|	320|	198|	3
|898|	802|	649|	318|	197|	3
|898|	803|	658|	317|	196|	3
|898|	801|	662|	316|	197|	3
|899|	803|	663|	315|	201|	3
|899|	803|	663|	314|	205|	3
|899|	801|	665|	314|	204|	2
|899|	801|	667|	313|	212|	2
|897|	802|	670|	313|	212|	2
|899|	801|	672|	313|	210|	2
|899|	800|	674|	311|	209|	2
|899|	799|	676|	311|	207|	2
|899|	799|	677|	311|	199|	2
|899|	798|	677|	310|	193|	1
|899|	797|	677|	310|	188|	2
|899|	801|	678|	309|	183|	2
|899|	800|	677|	309|	175|	2
|899|	799|	677|	309|	168|	2
|899|	797|	678|	309|	162|	2
|898|	794|	678|	308|	156|	2
|901|	796|	678|	308|	150|	2
|902|	795|	677|	307|	147|	2
|902|	796|	676|	307|	144|	2
|903|	797|	675|	306|	142|	2
|903|	796|	674|	306|	142|	2
|903|	798|	673|	306|	144|	1
|903|	798|	673|	305|	147|	1
|903|	797|	673|	305|	151|	2
|903|	798|	673|	304|	156|	2
|905|	797|	673|	304|	161|	1
|909|	797|	671|	303|	167|	2
|909|	796|	671|	303|	173|	1
|910|	797|	669|	303|	175|	2
|913|	799|	668|	304|	178|	1
|913|	799|	666|	303|	180|	2
|914|	801|	665|	303|	180|	1
|914|	802|	663|	303|	180|	1
|914|	804|	661|	303|	180|	2
|914|	803|	660|	303|	178|	2
|915|	803|	659|	302|	178|	2
|913|	802|	658|	303|	177|	2
|913|	799|	657|	303|	176|	2
|914|	800|	656|	304|	178|	3
|915|	799|	656|	304|	180|	2
|915|	797|	655|	304|	183|	3
|916|	797|	654|	303|	186|	3
|917|	797|	654|	303|	188|	4
|917|	796|	652|	302|	190|	3
|918|	795|	652|	302|	193|	4
|918|	796|	653|	302|	196|	3
|919|	795|	653|	302|	198|	4
|922|	795|	653|	302|	200|	4
|922|	793|	654|	302|	201|	4
|923|	791|	655|	302|	199|	4
|923|	790|	655|	302|	199|	4
|924|	790|	656|	301|	198|	4
|925|	790|	657|	302|	196|	5
|925|	789|	658|	302|	196|	5
|926|	787|	659|	302|	197|	5
|927|	787|	659|	302|	197|	4
|927|	785|	660|	302|	199|	6
|928|	785|	661|	302|	203|	6
|928|	785|	662|	302|	205|	6
|927|	784|	662|	302|	209|	6
|930|	782|	663|	302|	214|	6
|930|	782|	664|	302|	215|	6
|929|	782|	665|	302|	218|	6
|929|	781|	665|	302|	220|	6
|929|	781|	666|	302|	218|	6
|929|	781|	666|	302|	217|	6
|929|	781|	667|	302|	215|	6
|929|	780|	668|	302|	211|	6
|929|	778|	669|	302|	209|	6
|929|	779|	670|	302|	206|	5
|930|	778|	672|	303|	202|	6
|930|	776|	673|	303|	199|	6
|931|	776|	673|	302|	196|	5
|931|	777|	674|	303|	193|	6
|932|	775|	673|	303|	191|	7
|931|	774|	674|	303|	188|	7
|931|	774|	673|	303|	186|	6
|931|	772|	671|	303|	185|	6
|931|	771|	669|	304|	186|	7
|931|	770|	669|	303|	185|	6
|931|	770|	671|	304|	187|	6
|931|	770|	672|	304|	189|	6
|930|	770|	673|	304|	189|	6
|930|	769|	676|	304|	191|	6
|930|	769|	677|	304|	192|	6
|931|	767|	679|	304|	191|	6
|931|	767|	681|	305|	190|	5
|931|	767|	681|	305|	189|	6
|931|	767|	683|	305|	187|	5
|931|	766|	685|	306|	186|	5
|930|	764|	687|	306|	183|	5
|930|	762|	689|	307|	183|	4
|930|	762|	689|	307|	183|	3


## Reported Photoresistor Values Under Different Lighting Conditions SUMMARY
<img width="809" alt="Screen Shot 2021-12-07 at 18 31 34" src="https://user-images.githubusercontent.com/59708333/145122292-16f8ddb1-9caf-46e2-8dd8-1640cedeb142.png"> <br>

## Converted Photoresistor Values Under Different Lighting Conditions
|Flashlight Directly Above|Flashlight Hovering|Daylight|Shade|Finger Covering|Dark Fabric Covering|
| :---| ----| ----| ----| ----| ----|
| 120 | 107 | 56 | 27 | 8 | 1|
| 120 | 107 | 55 | 27 | 8 | 1
| 120 | 108 | 55 | 27 | 8 | 1
| 120 | 108 | 55 | 27 | 8 | 1
| 120 | 108 | 54 | 27 | 8 | 1
| 120 | 108 | 53 | 27 | 9 | 1
| 120 | 109 | 53 | 27 | 9 | 1
| 120 | 108 | 53 | 27 | 9 | 1
| 120 | 109 | 53 | 27 | 9 | 1
| 120 | 109 | 53 | 27 | 9 | 1
| 120 | 109 | 53 | 27 | 9 | 1
| 120 | 109 | 53 | 27 | 9 | 1
| 120 | 109 | 53 | 28 | 8 | 1
| 120 | 109 | 53 | 28 | 8 | 1
| 119 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 52 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 53 | 28 | 8 | 1
| 120 | 108 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 108 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 9 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 52 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 109 | 51 | 28 | 8 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 109 | 50 | 28 | 8 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 109 | 50 | 27 | 9 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 109 | 50 | 28 | 9 | 1
| 120 | 108 | 50 | 28 | 9 | 1
| 120 | 108 | 50 | 28 | 9 | 1
| 120 | 108 | 50 | 28 | 8 | 1
| 120 | 108 | 49 | 28 | 8 | 1
| 120 | 108 | 49 | 28 | 8 | 1
| 120 | 108 | 48 | 28 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 49 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 120 | 108 | 48 | 27 | 8 | 1
| 119 | 108 | 48 | 27 | 8 | 1

## Converted Photoresistor Values Under Different Lighting Conditions SUMMARY
<img width="811" alt="Screen Shot 2021-12-07 at 18 31 58" src="https://user-images.githubusercontent.com/59708333/145122213-a113a38e-8962-4c81-b76f-647072dfac45.png"> <br>

______________

# Potentiometer
In order to correctly implement the potentiometer in the program, it first had to be characterized for its maximum, nominal, and minimum values. The numbers reported in the [table below](https://github.com/zhannaklimanova/Synth/wiki/Component-Characterization#reported-potentiometer-values-with-low-sampling-rate) correspond to a component characterization test where the potentiometer knob is being slowly turned while the resistance is sampled at a rate of 200 ms. <br>

After the potentiometer characterization, it was concluded that the minimum and maximum values reported by the sensor would not exceed 0 and 1023 respectively. Based on these values, the formula below mapped the [0, 1023] potentiometer range to the [0, 127] PROGRAM_CHANGE data byte range. <br>
`New_Value = ( (Old Value – Sensor_Min) / (Sensor_Max– Sensor_Min) ) * (MIDI_Max – MIDI_Min) + MIDI_Min` <br>

## Reported Potentiometer Values With Low Sampling Rate
| Potentiometer Values |
| :---|
| 0 |
|15 |
| 30 |
| 40 |
| 45 |
| 47 |
| 59 |
| 78 |
| 87 |
| 103 |
| 123 |
| 145 |
| 146 |
| 146 |
| 146 |
| 155 |
| 219 |
| 299 |
| 358 |
| 408 |
| 481 |
| 510 |
| 552 |
| 613 |
| 649 |
| 696 |
| 719 |
| 757 |
| 825 |
| 847 |
| 876 |
| 912 |
| 918 |
| 933 |
| 942 |
| 954 |
| 961 |
| 988 |
| 1004 |
| 1023 |