# About

BeHappy utilizes AviSynth for audio decoding and filtering. AviSynth is a script based frameserver primary meant for video editing, but can also be used for audio editing.  

Each encoding job in BeHappy generates an AviSynth script in the background and pipes the decoded audio samples to the chosen encoder.

Functionality of these scripts is saved in extension plugin files which are loaded at application start. Configuration of these source and dsp scripts and encoders is done via GUI inside BeHappy.