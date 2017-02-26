## AviSynth (AVS)
Firstly a working AVS environment is mandatory. The prefered way is to install it on your system.
- If you do video editing and encoding then you probably have already AVS installed. BeHappy should work with all versions after v2.5.8, and AVS+ (32 bit only!).
- If you do no video encoding and have no idea about AVS then simply use the installer of the latest v2.6 release:  
<http://sourceforge.net/projects/avisynth2/files/AviSynth%202.6/AviSynth%202.6.0/>

## .NET 4.0
BeHappy needs .NET framework 4.0 installed, it is probably already on your system.  
If not:
- official MS download page: <https://www.microsoft.com/en-us/download/details.aspx?id=17718>
- installer repack by ricktendo: <http://repacks.net/forum/viewtopic.php?f=6&t=8>

## MS VC Runtimes
AVS and the utilized decoding filters may depend on various versions of the MS VC Runtimes.  
To avoid errors it is strongly recommened to install all of the available runtimes. This is generally a good idea because many applications depend on these runtime files and many application failures could be avoided by properly installing this.
- A very easy way to do this is using the excellent installer by _ricktendo_: <http://repacks.net/forum/viewtopic.php?f=6&t=125>
- As alternative there is the _All in One Runtimes_ installer by _sereby.org_: <https://www.sereby.org/site/All%20in%20One%20Runtimes&lang=en>  
but it includes more stuff like Flash and Silverlight. Make sure to disable unwanted components when using this installer.

## BeHappy
- There is no installer. BeHappy is provided as portable software in a 7z archive and as self extracting archive.
- Extract it to a folder where you have _write permissions as user_.  
It is **_not_** recommened to extract portable software with Admin-rights (Vista+) to the `C:\Program Files (x86)` folder.  
I recommend using a folder in your user files directory eg. `C:\Users\XXX\Progs`, or use `C:\Progs` or so.