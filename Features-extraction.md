### Extracting features from audio files
To use Machine Learning and create a classifier based on audio files alone, we need our data to be represented numerically. The first step is to process our dataset to extract relevant characteristics and store them in vector format. 
In 2008, Panagakis and al. said that there are three types of audio feature usually employed in music classification :
  - Timbral texture features : MFCCs, spectral spread, zero crossing rate,…
  - Rhythmics features : tempo,…
  - Pitch content features : chroma features,…

Here are the features that we chose for our model :
* [Mel-frequency Cepstral Coefficients](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Mel-frequency-cepstral-coefficients)
* [Chroma features](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Chroma-features)
* [Tempo](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Chroma-features)
* [Zero-crossing rate](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Zero-crossing-rate)
* [Spectral roll-off](https://github.com/erwanrh/ML_Python-Music_Classification/wiki/Spectral-roll-off)