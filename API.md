# Threadfin API

API (without authentication):
- API has to be enabled within the settings
Example API request with curl
Getting the status:
```
  curl -X POST -H "Content-Type: application/json" -d '{"cmd":"status"}' http://localhost:34400/api/
```

***
API (with authentication):
- API has to be enabled within the settings
- API has to be enabled within the authentication settings
- User needs the right to perform API requests

After every API request a new token will be generated, this one is guilty for 60 Minutes can be used only once.
In every response will be a new token for the next request.


Example API Request with curl:
1. step Login:
Request
```
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"login","username":"plex","password":"123"}' http://localhost:34400/api/
```
Response:

```
{
  "status": true,
  "token": "U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv"
}
```

2. Step Requesting the status:
Request:
```
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"status","token":"U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv"}' http://localhost:4400/api/
```
Response:

```
{
  "epg.source": "XEPG",
  "status": true,
  "streams.active": 7,
  "streams.all": 63,
  "streams.xepg": 2,
  "token": "mXiG1NE1MrTXDtyh7PxRHK5z8iPI_LzxsQmY-LFn",
  "url.dvr": "localhost:34400",
  "url.m3u": "http://localhost:34400/m3u/threadfin.m3u",
  "url.xepg": "http://localhost:34400/xmltv/threadfin.xml",
  "version.api": "1.1.0",
  "version.threadfin": "1.3.0"
}
```

Commands list:
- login
- status
- getCurrentlyUsedChannels
- updateM3U
- updateHDHR
- updateXMLTV
- updateXEPG

**Example API command for "getCurrentlyUsedChannels" on Windows**

Use this to show active playlists, which channels in that playlist are being watched and how many active client connections each watched channel has.
```
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"getCurrentlyUsedChannels\"}" http://localhost:34400/api/
```
Alternatively, you can of course execute these commands from a different computer by using the Threadfin DVR IP, assuming you have your network configured for that.