# New Job Tab
_The steps listed here are also enumerated at the main window **[1] – [5]**_  
## [1] Source
- It is possible to add several source files at once, but note that all settings configured on the GUI are applied to all source files. You will probably work with a single source file at once because every source may need different dsp and encoding settings.
- Move files per drag‘n drop on **files box**; or click on `Add...`; or use the **context menu** at the **groupbox head**.
- You can _not remove single files_ from source files box, only remove _all files_ with a click on `Clear`
- Choose a suitable decoder plugin from dropdown box. To make decision easier you can filter the list by using the **Filetype filters** from **context menu**. Make sure you choose a plugin that is compatible with _all_ added source files.
- Configure the plugin as needed, not all plugins are configurable.

## [2] Tweak
- These special tweaks are rarely needed for normal encodings.

## [3] Digital Signal Processing
- Choose DSP filter and configure as needed.

## [4] Destination
- Choose the desired encoder and configure it as needed. If the encoder is _grayed out_ then the _required executable file is missing_.
- If desired change the save location with a click on `Save...`

## [5] Operations
- **`Show script`**: Opens a text window with the generated avs script to inspect it.
- **`Export script`**: Saves the script to harddisk.
- **`Preview`**: Opens the media player associated with avs scripts.  
  - `Omit encoder script`: Every encoder can have a script function defined to force the encoders expected bitstream format.  
For previewing this script can be omited.
- **`Enqueue`**: Accepts the settings for the current source file[s] and generate the jobs  
  - `Start jobs instantly`: Start executing the jobs immediately, jobs already in joblist with **waiting status** are also started.