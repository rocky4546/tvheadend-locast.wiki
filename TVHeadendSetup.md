h2. TVHeadend-Locast version 0.7.5 (3/23/2021)
Product is called cabernet for (Cable Network)

https://github.com/rocky4546/tvheadend-locast/releases
Working on getting a service that will take the Locast server stream, clean it and feed it into TVHeadend and other DVRs (Also tested on Emby and should work on Plex).  It works on the subscription and free versions.  Also it runs on Linux and Windows as a service. Windows has a installer.  Once installed, setup is easy with TVHeadend.
1) Setup the automatic IPTV network
!https://live.staticflickr.com/65535/50907021697_66340eefca_z.jpg!
Make sure to set the number of tuners to 1.  Locast does not like the speed of channel changes during initial scanning. Doing a force scan will create the mux and service values.
2) Next you can setup the grabber.  I use a URL grabber which is an extremely small file
!https://live.staticflickr.com/65535/50906195633_0bf9a77ee5.jpg!
Have the grabber run and populate the EPG data into the EPG Grabber Channels tab.
3) In the Channel view, select Map all channels.
!https://live.staticflickr.com/65535/50907021742_a862183f20.jpg!
This will tie the services, EPG and channels together, automatically.  After this, re-grab the EPG data.  This will populate the EPG tab with shows.  I also updated the Number column with the channel number, but is not required.
4) Display the TVGUIDE.  This appliance has special features which maps the tvheadend genre, giving colors on tvguides.  It also has enhanced guide descriptions and optional additional channel notations if you use many streams. Below is the Kodi tvguide using the pvr.hts plugin.
!https://live.staticflickr.com/65535/50906896541_eeb9b1e268.jpg!
