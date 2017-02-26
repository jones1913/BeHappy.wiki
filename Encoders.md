## General
A bunch of useful encoder executables is provided in the installation archive.  
Encoders can be found in `\BeHappy\encoders\` folder. There exist encoders which can not included in download archive due to licensing restrictions (most of the AAC encoders), or they need support files to be extracted from other applications (Winamp, iTunes).

## QAAC
QAAC needs runtime files from _iTunes/Quicktime._ There are two ways to get them:  
- install iTunes or Quicktime software on your system (not recommended until you have Apple hardware in use)
  - afterwards rename `\BeHappy\encoders\qaac\_qaac.exe` to `\BeHappy\encoders\qaac\qaac.exe`

**_or:_**  

- extract the required files from the Quicktime installer using the _makeportable.zip_ from this site: <https://sites.google.com/site/qaacpage/cabinet>
  1. place _makeportable.cmd_  next to _QuickTimeInstaller.exe_ or _iTunesSetup.exe_ and run it
  2. copy the extracted files to `\BeHappy\encoders\qaac\QTfiles\` and rename `_qaac.exe` to `qaac.exe`.  
This folder contains also a _.txt file_ with a list of the required files.

## FDK AAC
FDK must be compiled from source by yourself. There exist a helper script that automate the process for you.  

1. follow the instructions described at <https://github.com/nu774/fdkaac_autobuild>
2. copy the compiled `fdkaac.exe` to `\BeHappy\encoders\`

## FHG AAC
FHG needs runtime files from Winamp.  

1. follow the instructions described at the frontpage of fhgaac repository: <https://github.com/tmkk/fhgaacenc/>
2. copy the required files to `\BeHappy\encoders\fhgaac\`, then rename `_fhgaacenc.exe` to `fhgaacenc.exe`.  
This folder contains also a _.txt file_ with a list of the required files.