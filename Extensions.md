Extension files provide the functionality of source, dsp and encoder plugins, they are located at `\BeHappy\extensions\*.ext`.  
Naming convention is:  
- `s_***.ext` for source plugins
- `d_***.ext` for dsp plugins
- `e_***.ext` for encoder plugins  

The avs-scripts, encoder commandlines and GUI structure of plugins are described in _XML_ format in these files.  

The advantage of this approach is that users can create or edit plugins of their favourite encoders without having to know C#.  
(However, knowledge of editing xml files is required)

Examples of the syntax can be found at `\BeHappy\extensions\extension_specs\*`.