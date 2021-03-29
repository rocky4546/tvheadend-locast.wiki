## Unix:

NOTE: You do not have to have a subscription, but need to be in an area locast provides service.  Just create the free account at locast.org and enter the data in the config.ini as indicated below:

1. Grab the source zip file for the release at   https://github.com/rocky4546/tvheadend-locast/releases
1. Unzip it in a folder of your choosing
1. Take the config_example.ini at the location ./lib/tvheadend/ and place it in the top level folder renamed to config.ini
1. Edit the config.ini and and update the username and password lines with the login you created at locast.org.
1. Before creating a service, try starting the app from the command line.  It should run as a normal user.  Type "python3 tvh_main.py" from the top level folder.
1. Start a browser on your network and hit the URL http://[IP]:6077/  That should bring up the website for the app.  
1. Click on XML/JSON Links
1. This brings up the list of URLs available.  If you have something like VLC installed, then clicking on the /playlist link should launch VLC with the list of channels you can play.  You should be able to just click on one of the channels in VLC to get it to play.
1. To make a service, go to ./lib/tvheadend/service/Unix/ Read the top of the locast.service file and follow the instructions.

Once you have tested the installation, it is time to integrate it into tvheadend.

## Windows
Download the windows installer in the release area.  The installer can run as either a normal user or an administrator.  Installing into the Program Files area and adding a service is only available using administration mode.  The app has been upgraded and no longer requires ffmpeg to run.  As part of the installation, the ffmpeg install can be skipped. Once installed, the service will be installed into the Windows OS, but not running.  Go into Windows Services and find TVHeadend-Locast service to start it.
