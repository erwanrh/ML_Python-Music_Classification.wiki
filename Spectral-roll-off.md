The roll-off frequency is defined for each frame as the center frequency for a spectrogram bin such that at least `roll_percent` (0.85 by default) of the energy of the spectrum in this frame is contained in this bin and the bins below. This can be used, for example, to approximate the maximum (or minimum) frequency by setting `roll_percent` to a value close to 1 (or 0).

Here is the minimum roll-off and maximum roll-off of four songs from four different genres. 
![rolloff](https://github.com/erwanrh/ML_Python-Music_Classification/blob/main/Python/Outputs/Roll off.png?raw=true)