# Data
### Dataset : GTZAN and improvements 
In 2002, Tzanetakis present a new well-known musical dataset : the GTZAN dataset. It consists of 10 groups of 100 song extracts of 30 seconds, so a total of 1000 musical extracts. Each group represent a musical genre in the following list : classical, disco, country, rock, pop, metal, blues, jazz, hiphop and reggae. 
We found the link of this dataset on Kaggle which comes pre-organised into folders for each genre. This dataset is very interesting because classes are already well balanced. However, it is quite small, some of the tracks are mislabeled and others come from the same song. 

So, we decided to improve this dataset by adding new songs and new genres using webscrapping on YouTube. To do that, we chose some well-known labelled playlist on YouTube to add songs in existing genres and to add new genres. 

Here is the examples of four songs from four different genres. 
![alt text](Phttps://github.com/erwanrh/ML_Python-Music_Classification/blob/main/Python/Outputs/waveforms.png?raw=true "Waveplot visualization of 4 different-genre musical extracts")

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

#### MFCCs
The timbre can be defined as the quality or color of a music. We can find the timbral qualities of a music with its spectral information. Previous research papers have shown that MFCCs are a powerful tool to represent the spectral content of a audio file.
In sound processing, the mel-frequency cepstrum is a representation of the short-term power spectrum of a sound, based on a linear cosine transform of a log power spectrum on a nonlinear mel scale of frequency. Mel-frequency cepstral coefficients (MFCCs) are coefficients that collectively make up an MFC and are derived from the following steps for one audio file :
  - Division of the audio file into small frames of 20-40 ms: the resulting vector is a time series representing the audio file.
  - Estimation of the power spectrum for each frame using the Fourier Transform. It is equivalent to the power present for each frequency band within that frame.
  - For each output, a mel-spaced filterbank is used to highlight the most relevant frequency bands. Each filter is related to a particular frequency band and only keeps values that fall inside this range resulting in a series of filterbank energies.
  - Computation of the logarithms of the filterbank energies.
  - Transformation on the logarithms into discrete cosine and deletion of approximately half of the results.
 
Here is the mel-frequency spectrogram of four songs from four different genres. 
![alt text](Python/Outputs/MFCs.png "Mel-frequency spectrogram of 4 different-genre musical extracts")

#### Chroma features
These features are related to musical notes in a song. It is the estimation of the intensity with which each note is present in an audio file and how the changes between two notes occurs in time. These information are useful because each musical genre tends towards different key signature that is the most frequently played note in a song.
A chromagram has shape `(12, n_frames)`. 12 for each of the 12 semitones in an octave C, C#, D..., B. Each bin in the chroma spectrogram represents the average energy of that semitone (across all octaves). `n_frames` is the number of time-frames in the spectrogram. Each frame is `hop_length/sr` seconds long, with `sr` is the sample rate of the loaded audio file. To go to a given time in seconds in this spectrogram, compute `frame_no = int(time/hop_length/sr)`.

Here is the chromagram of four songs from four different genres. 
![alt text](Python/Outputs/Chromagrams.png "Chromagram of 4 different-genre musical extracts")

#### Tempo
To classify music, an estimation of the average musical tempo is useful as a song includes several tempo changes throughout its duration. Indeed, each musical genre is usually played at different speeds.  A lot of music are set to a fixed number of beats per minute. We can estimate the number of beats per minute and rhythmics emphases given the rhythmic emphasis placed on each beat of a bar.

Here is the tempogram of four songs from four different genres. 
![alt text](Python/Outputs/Tempograms.png "Tempogram of 4 different-genre musical extracts")
