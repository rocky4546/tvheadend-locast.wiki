Access to the URLs via the main URL **http://[IP address]:[port]/**
The default port is 6077, so if installed on the local computer, the browser URL would be
http://localhost:6077/

Otherwise, you can use the IP address of the server where it is installed.

* Home Page: / - provides a list of pages available on this service
* HDHomerun URLs:
  - /discover.json - HDHR - provides service metadata
  - /lineup_status.json - HDHR - provides the stream source information
  - /lineup.json - HDHR - provides a list of channel favorites with metadata in JSON format
  - /lineup.xml - HDHR - Channel list in XML format
  - /dms/device.xml - HDHR - DLNA/SSDP device description response
* New URLs:
  - /html/configform.html - Configuration editor
  - /channels.m3u - M3U formatted channel list
  - /xmltv.xml - XMLTV formatted EPG
  - /playlist - Same as channels.m3u. Used to launch video player with channel list, such as, VLC.
* Plex-based URLs: (used by locast2plex)
  - /device.xml - DLNA/SSDP device description response
* Streaming URLs:
  - /watch/[#id]
  - /auto/v[#id]
  - /auto/v[channel number]  (HDHomerun format)

