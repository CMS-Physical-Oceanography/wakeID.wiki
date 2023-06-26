**Spectrogram**

In MATLAB there is a function called spectrogram that does most of the heavy lifting for a FFT for you. 

Spectrogram(X,L,Olap,fr,fs)
- Input signal X 
  - As far as we can tell, spectrogram does not perform any detrending or normalization for you. Therefore it is 
important to normalize your data (if windowing normalize by multiplying by fs/L if not normalize by fs/N).
- Window of length L, automatically set to a hamming window. 
  - It is suggested that the window length is just slightly longer then the event you are studying. It is best to do this so the hamming window doesn't dampen down parts of the signal you are trying to study. It is also recommended that your sample rate and window length share the same base due to how the nature that spectrogram calculates the frequencies and number of windows.
- Overlap of length Olap, length of overlap is dependent on the user, higher overlaps will give higher resolution at the cost of more memory usage for your computer. 
  - Some amount of overlap is recommended or else the output data will have large amounts of error. 
- Frequency range (fr) the frequency range standard ranges from 0 in steps of your fundamental frequency (fs/L) to your Nyquist frequency. 
  - In our experiments in order to cut out a lot of the excess dead space we limited the range to 0:fs/L:1.5
- Sample rate (fs), our sample rate for our pressure sensor was 16.66Hz. Spectrogram expects your fs to be in Hz.





