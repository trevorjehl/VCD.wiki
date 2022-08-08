This document will provide a brief overview of all functions in this file, finishing with an explanation of how to use the code, either from a command prompt or from another python script.

The functions are ordered from least complex to most complex, and thus the most abstracted and difficult to understand functions will be explained towards the bottom of this document. I would suggest starting from the bottom of this document, and reading the upper parts as needed.

*readFile*
* Read a wav file into a list of integers. The wav file can be mono or stereo, but only one channel will be used. 
* Returns the sampling rate of the file, the 'samples' list of integers from the audio file, the length of the audio file (in seconds), a time_array with seconds corresponding to each sample in the samples list, and audio_startstop

*downSample*
* Downsamples the sound list so that the graph doesn't have to display as many points.
* The 'strength' of the downsampling can be adjusted via a global variable at the top of the file (DOWNSAMPLE_FACTOR).

*butterBandpass*
* Given the 'samples' list from readFile, and a tuple of frequencies (min_frequency, max_frequency), as well as the sample rate of the audio file, select the frequencies between the two passed in frequencies, and return a new list of samples.
* The 'strength' of the filtering can be adjusted via a global variable at the top of the file (N_BUTTER_PASS).

*spectralAnalysis*
* Perform a fast Fourier transform (FFT) on the passed in samples data, returning a frequencies array (list of frequencies contained in the file), times array (the x-axis), and spectrogram (containing the intensity of the frequencies as time progresses).
* There is a fundamental trade-off when completing an FFT between granularity in the frequency domain and the time domain. The parameters in the *signal.spectrogram* function can be adjusted as needed, however they are currently set to a few standard settings I have found.
* See further documentation [here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.spectrogram.html).

*findPeaksAtTime*
* After the spectral analysis is completed, this function implements a peak-finding algorithm to find the peak frequencies at a single slice of time.
* The number of peaks returned per slice in time can be adjusted via global variable 'N_SPECTRAL_PEAKS'.

*makeAmplitudeGraph, makeSpectrogram, graphSpectralPeaks*
* These three functions use pyplot to plot the data.

***doAnalysis***
* Given a file path, a list of the start and end times of the audio file to consider (in seconds), and the audio frequencies to consider, the function will call all of the above functions in the correct order, graphing all relevant data.
* The function will **not** call plt.show(), however the graph is fully prepared and ready to be shown. plt.show() is not called so that if another script wants to use all of these functions, the other script won't be interrupted by displaying a graph in the middle of the program.

**main**
* Interprets command line call, raising exceptions if the program was not used correctly. The program expects to be called as follows below. Note that the command line should be navigated to the folder containing both the sound file and respiration_phase.py.
```console
foo@bar:~$ python3 respiration_phase.py '~/your_breathing_data.txt' time_start time_end
```