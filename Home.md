I created this application shortly after I gained access to the linux version of [HDHR DVR](https://www.kickstarter.com/projects/1275320038/hdhomerun-dvr-the-dvr-re-imagined/updates) record engine in January 2016. I started with notranscom and added more and more features. Previously to this I had been using WMC as a solution and had a simple shell script to accomplish these tasks. Python made it easier to do things than shell.

I don't foresee myself doing much more development with these scripts but I wanted to preserve the code here. The docs are outdated but here are some of the future additions:

* Fix lack of failsafe for matching movies
* Fix transcoding movies bug
* Fix episode library scanner (revamped clean.py) 
* Option to Redo from already processed files
* Option to use an FFMPEG Variant (instead of handbrake)
* Option to use an MP4 Variant (for increased file compatibility)
* Addition of a width and aspect ratio detector for improved cropping (better than handbrake)
* Addition of a Plex updater (auto updates plex)
* Addition of an archived log deleter (deletes very old logs)
* Addition of Local web interface
* Addition of Mac and Windows versions
* Addition of Linux, Mac, and Windows command line
* Addition of Linux, Mac, and Windows gui
* Ability to skip commercial scan
* Ability to skip transcoding
* Ability to specify the number of kept shows for clean.py
* Ability to specify the number of days already processed original files are kept (grave folders)
* Ability to use homerun_record.conf to specify the recording directory
* Ability to choose which files are kept when processing (elementary streams, original file, new file without commercials, etc)
* Ability to delete empty season folders when clean.py removes all files in a folder
* Ability to probe hdhomerun for currently playing files and exclude them from VP
* Ability to keep looping through recordings after processlist.py is finished until no recordings are left
* Find better way of probing the hdhomerun for in process recordings than the log
