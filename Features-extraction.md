### Extracting features from audio files
To use Machine Learning and create a classifier based on audio files alone, we need our data to be represented numerically. The first step is to process our dataset to extract relevant characteristics and store them in vector format. 
In 2008, Panagakis and al. said that there are three types of audio feature usually employed in music classification :
  - Timbral texture features : MFCCs, spectral spread, zero crossing rate,…
  - Rhythmics features : tempo,…
  - Pitch content features : chroma features,…

We tested a lot of them but here are the remaining one, used in our model (we chose to use one type of feature per category):
  - Mel-frequency Cepstral Coefficients (MFCCs)
  - Chroma features
  - Tempo

#### Tempo
To classify music, an estimation of the average musical tempo is useful as a song includes several tempo changes throughout its duration. Indeed, each musical genre is usually played at different speeds.  A lot of music are set to a fixed number of beats per minute. We can estimate the number of beats per minute and rhythmics emphases given the rhythmic emphasis placed on each beat of a bar.

Here is the tempogram of four songs from four different genres. 
![tempo](https://github.com/erwanrh/ML_Python-Music_Classification/blob/main/Python/Outputs/Tempograms.png?raw=true)
