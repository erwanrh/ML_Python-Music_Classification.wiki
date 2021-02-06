### Extracting features from audio files
To use Machine Learning and create a classifier based on audio files alone, we need our data to be represented numerically. The first step is to load all the audio files. With librosa, we can load an audio file as a floating point time series automatically resampled to the given rate (i.e. 22050 for us). Even if we have 30 seconds length extracts, our resulting time series can have different number of observations. That's why, after loading all the dataset, we cut the time series so that they all have the same number of observations.

After that, we need to process our dataset to extract relevant characteristics and store them in vector format. 
In 2008, Panagakis and al. said that there are three types of audio feature usually employed in music classification :
  - Timbral texture features : MFCCs, spectral spread, zero crossing rate,…
  - Rhythmics features : tempo,…
  - Pitch content features : chroma features,…

Here are the features that we chose for our model :
* [Mel-frequency Cepstral Coefficients](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Mel-frequency-cepstral-coefficients)
* [Chroma features](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Chroma-features)
* [Tempo](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Tempo)
* [Zero-crossing rate](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Zero-crossing-rate)
* [Spectral roll-off](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Spectral-roll-off)