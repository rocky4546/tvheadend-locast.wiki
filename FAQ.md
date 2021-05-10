#### I see a log message "Unable to load xxx module"?

These are associated with optional modules that provide additional functionality. As in example, the cryptography module is used to encrypt passwords in the config.ini file.  By default, passwords are in the clear.  If you want encryption, then install the module, restart the service and enable use_encryption.

### MS WINDOWS
#### I see a log message stating ffmpeg and ffprobe are missing?
MS Windows does not by default have ffmpeg executables installed.  By default, the app does not use them, but if the stream type or stream filter is changed to use either ffmpeg or ffprobe, then ffmpeg needs to be installed.  ffmpeg installation is available during the installation of cabernet.

#### The service is not running, where are the logs?
Logs are located in the $TEMP\cabernet folder.  To see the service details, bring up a cmd window and cd to the lib\tvheadend\service\Windows folder. Review the help on nssm by typing the command nssm -h.  To review the service settings, type "nssm edit tvheadend-locast". Logs are defined in the I/O tab.

#### Can I run the app from the command line?
Yes, however, be aware of the permissions in the data folder.  Database files can be read-only to the user. Removing the database files and having them re-generate will guarantee access.  To run the script, cd to the top level install folder and type
<pre>
    python tvh_main.py -c (path to config.ini)
</pre>
