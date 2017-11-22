Welcome to the php wiki!
## Prerequisites:  
SpeechRecognition module : pip install speechrecognition (import speech_recognition)  
[SpeechRecognition](https://pypi.python.org/pypi/SpeechRecognition/)  
PyAudio: [PyAudio](https://pypi.python.org/pypi/PyAudio)    


To use all of the functionality of the library, you should have:

* Python 2.6, 2.7, or 3.3+ (required)  
* PyAudio 0.2.11+ (required only if you need to use microphone input, Microphone)
* PocketSphinx (required only if you need to use the Sphinx recognizer, recognizer_instance.recognize_sphinx)    


As the error states you either don't have swing installed or it is not on your path. You are obviously on Windows so you need to download the swing executable from the swig website - download the latest windows package and either unzip it to a directory on your existing path or to a new directory and add it to your path. Easiest, of course, is to unzip it to a new directory and then run your pip command in that directory.

What is swing anyway? Swing parses the interface definitions of code written in C/C++ and can output 'glue code' to allow code written in Python & a pile, currently 22, of other programming or scripting languages to use the C/C++ code transparently. Swing is free, open source and compatible with both open source and commercial use.
Should I keep it to hand? In most cases that I know of in python swing is only invoked during the installation or setup phase but since that setup phase will be used every time that any package built with swing is installed or upgraded there is no reason to get rid of it and quite a lot of reasons to have it somewhere on your path.    

**Errs**:  
[Visual c++ required](https://stackoverflow.com/questions/47253638/error-microsoft-visual-c-14-0-is-required-when-installing-python-package)  
[swing.exe not found](https://stackoverflow.com/questions/44504899/installing-pocketsphinx-python-module-command-swig-exe-failed)


  
* Google API Client Library for Python (required only if you need to use the Google Cloud Speech API, recognizer_instance.recognize_google_cloud)   
* FLAC encoder (required only if the system is not x86-based Windows/Linux/OS X)   
[API KEY](https://stackoverflow.com/questions/35409727/where-is-google-speech-api-key)
  [API eg](https://mikepultz.com/2013/07/google-speech-api-full-duplex-php-version/)
