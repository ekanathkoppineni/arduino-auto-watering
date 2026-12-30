Calibration - [Measuring what my sensor reads in known conditions so I can choose the right threshold]

Threshold - [The cutoff number where the Arduino decides the soil is too dry]

Dry soil reading - [1023, which is the highest number analogRead() can give]

Straight water reading - [About 425 to 440]

Wet soil reading - [Not measured yet, it should be between the dry and water readings]

Higher moisture value - [Means the soil is drier]

Lower moisture value - [Means the soil is wetter]

if (moisture > 700) - [Checks whether the soil is dry enough to need water]

programmer is not responding - [An upload error that means my computer could not talk to the Arduino]

Serial Monitor - [Needs to be closed while uploading, because it uses the same connection as the uploader]

COM port - [The connection my computer uses to talk to the Arduino, it needs to be selected in Tools -> Port]
