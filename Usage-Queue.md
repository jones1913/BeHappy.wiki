# Queue tab

- Jobs are listed in the listbox at the top area, at the bottom is a text box wich shows informations about the selected _running job._
- Job status can be toggled via double click or context menu

## Parallel Jobs
Define how many jobs are allowed to run parallel. Most audio encoders are still _single threaded_ these days, overall encoding duration can be greatly reduced on a multicore cpu by running multiple jobs at once.
But there are factors to be considered which reduce the multithreading capacity:
  - decoding of source files also needs cpu time
  - disk accesses can also limit speed, especially on a mechanical hard disk  

Best decoding speeds can be achieved by using _demuxed audio files_ and a source filter that needs _no index_.  
Altough BeHappy can open audio streams inside video files using **FFAudioSource** and **LWLibAVSource** there are two drawbacks with this method:  

1. the source file needs to be _indexed_ which adds a delay before the encoding can be started
2. disk accesses are more demanding with this method because the source filter reads the _audio and video data_, altough the video data are discarded later.  

- I found out that with high bitrate source files (bluray audio + video in mkv) the encoding speed can decrease significantly when running 2 or more jobs at once due to heavy disk accesses.

- Note that if a file is currently indexed the next job starts not until index is finished.

## Other Controls:
- **`Start`**: Start encoding; execution always begins with the first entry in list. Only Waiting jobs are processed.
- **`Stop`**: Stop execution of joblist, currently running jobs are finished.
- **`Abort`**: Abort immediately and kill all running encoder processes.
- **`Delete`**: Delete selected jobs, except **Processing** jobs
- **`Delete All`**: Delete all jobs which are not **Processing**, **Waiting**, or **Postponed**
- **`Keep output on error`**: Preserve the encoding result even if the job was aborted by error or by user.
- **`Process Priority`**: Change priority of the encoder process. Usually it is not required to change this setting.  
_Higher priorities does not_ mean nessecarily a higher encoding speed.
- **`Move Up/Down`**: Change start order, jobs running _from top to down_
