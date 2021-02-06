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

#### Chroma features
These features are related to musical notes in a song. It is the estimation of the intensity with which each note is present in an audio file and how the changes between two notes occurs in time. These information are useful because each musical genre tends towards different key signature that is the most frequently played note in a song.
A chromagram has shape `(12, n_frames)`. 12 for each of the 12 semitones in an octave C, C#, D..., B. Each bin in the chroma spectrogram represents the average energy of that semitone (across all octaves). `n_frames` is the number of time-frames in the spectrogram. Each frame is `hop_length/sr` seconds long, with `sr` is the sample rate of the loaded audio file. To go to a given time in seconds in this spectrogram, compute `frame_no = int(time/hop_length/sr)`.

Here is the chromagram of four songs from four different genres. 
![chroma](https://github.com/erwanrh/ML_Python-Music_Classification/blob/main/Python/Outputs/Chromagrams.png?raw=true)

#### Tempo
To classify music, an estimation of the average musical tempo is useful as a song includes several tempo changes throughout its duration. Indeed, each musical genre is usually played at different speeds.  A lot of music are set to a fixed number of beats per minute. We can estimate the number of beats per minute and rhythmics emphases given the rhythmic emphasis placed on each beat of a bar.

Here is the tempogram of four songs from four different genres. 
![tempo](https://github.com/erwanrh/ML_Python-Music_Classification/blob/main/Python/Outputs/Tempograms.png?raw=true)
