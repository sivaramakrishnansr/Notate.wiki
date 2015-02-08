### What is Notate?

Notate is an Android Application which records and converts live instruments and vocals into musical notation on the fly.

### How does it Work?

![Flow-Chart](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/Flow-Chart.png)

### What is the Yin Algorithm?

Yin algorithm is presented for the estimation of the fundamental frequency (F0) of speech or
musical sounds. It is based on the well-known autocorrelation method with a number of
modifications that combine to prevent errors. The algorithm has several desirable features. Error
rates are about three times lower than the best competing methods, as evaluated over a database of
speech recorded together with a laryngograph signal. There is no upper limit on the frequency
search range, so the algorithm is suited for high-pitched voices and music. 

Fast Fourier Transform could have been an alternative to Yin, but the former has found to be suboptimal and has worked in only a few cases.

### How does the Convertion of PCM to WAV take place?

The header of the wave file is written to the filewhich is provided [here](http://ccrma.stanford.edu/courses/422/projects/WaveFormat/) . After the header is written, the raw PCM data is written to the file. The header consists of either an integer value , a string value or a short value. Functions has been created to write to the file.

### Why convert PCM to WAV?

This enables the user to play his/her recording in any native music player. Also enables the user to share the recording with other users of the application.

### How does the Application Map the Pitch to Notes?

The pitch returned by Yin can be mapped as follows:

![Pitch to Note Mapping](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/freq-mapping.jpg.JPG)



### Screenshots
![Tab1](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/rsz_tab1.jpg)

![Tab2](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/rsz_tab2.jpg)

![Tab3](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/rsz_tab3.jpg)


### Testing

A [tone generator](http://onlinetonegenerator.com/) was used to generate different pitch. 
The application was tested with different ranges of frequencies. Along with this, the frequency of the tone generated was also tested using [PitchLab] (https://play.google.com/store/apps/details?id=com.symbolic.pitchlab&hl=en) . Notate returned identical results to both the tone generator and pitchlab.

The results for testing a pitch of frequency 440Hz for both PitchLab and Notate is shown Below

![Notate - 440](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/testing1.jpg)

![PitchLab 440](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/testing2.jpg)

### Future Improvements

There is a lot of scope for improvement with this application. A better intereactive music player can be created where the user can slow down the speed of recording, which would assist in learning. Also, the application can implement sharing of the recorded files using other applications such as viber and whatsapp.