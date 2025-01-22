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
  "systemInfo": {
    "appVersion": "1.8.0(29)",
    "apiVersion": "2.0.0",
    "epgSource": "XEPG",
    "systemURLs": {
      "dvr": "localhost:34400",
      "m3u": "http://localhost:34400/m3u/threadfin.m3u",
      "xepg": "http://localhost:34400/xmltv/threadfin.xml"
    },
    "channelInfo": {
      "activeChannels": 185,
      "allChannels": 2049,
      "xepgChannels": 46
    }
  },
  "token": "mXiG1NE1MrTXDtyh7PxRHK5z8iPI_LzxsQmY-LFn"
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


# Threadfin API Alternate Version

**API (without authentication):**
- **Requirement**: API must be enabled within the settings.  
- **Example API request with `curl`**:  

**Getting the Status:**
For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"status"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"status\"}" http://localhost:34400/api/
```

---

**API (with authentication):**  
**Requirements**:
- API must be enabled in the settings.
- Authentication must be enabled in the settings.
- The user must have the appropriate rights to perform API requests.  

**Important**:  
- After every API request, a new token is generated.  
- Tokens are valid for 60 minutes and can only be used once.  
- Each API response contains a new token for the next request.

---

**Example API Request (with authentication):**

**Step 1: Login**  
**Request:**  
For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"login","username":"plex","password":"123"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"login\",\"username\":\"plex\",\"password\":\"123\"}" http://localhost:34400/api/
```

**Response:**  
```json
{
  "token": "U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv"
}
```

**Step 2: Requesting the Status**
**Request:**  
For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"status","token":"U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"status\",\"token\":\"U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv\"}" http://localhost:34400/api/
```

**Response:**  
```json
{
  "systemInfo": {
    "appVersion": "1.8.0(29)",
    "apiVersion": "2.0.0",
    "epgSource": "XEPG",
    "systemURLs": {
      "dvr": "localhost:34400",
      "m3u": "http://localhost:34400/m3u/threadfin.m3u",
      "xepg": "http://localhost:34400/xmltv/threadfin.xml"
    },
    "channelInfo": {
      "activeChannels": 185,
      "allChannels": 2049,
      "xepgChannels": 46
    }
  },
  "token": "mXiG1NE1MrTXDtyh7PxRHK5z8iPI_LzxsQmY-LFn"
}
```

---

### Commands List:
The following commands can be used with the Threadfin API:
- `login`
- `status`
- `getCurrentlyUsedChannels`
- `updateM3U`
- `updateHDHR`
- `updateXMLTV`
- `updateXEPG`

---

#### Example Command: `getCurrentlyUsedChannels`

Use this command to display:
1. Active playlists.
2. Channels in the playlist being watched.
3. The number of active client connections per watched channel.

For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"getCurrentlyUsedChannels"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"getCurrentlyUsedChannels\"}" http://localhost:34400/api/
```

---

### Notes:
- You can execute these commands from a different computer by replacing `localhost` with the Threadfin DVR’s IP address. Ensure your network is configured correctly to allow access.


Here's your updated documentation with quick navigation links and a sample `updateM3U` command added. It is structured to improve readability and ease of navigation:

```markdown
# Threadfin API Alternate Version

This document provides details about using the Threadfin API, including examples for both Windows and Unix-based systems.

---

## Table of Contents:
- [API (without authentication)](#api-without-authentication)
- [API (with authentication)](#api-with-authentication)
  - [Step 1: Login](#step-1-login)
  - [Step 2: Requesting the Status](#step-2-requesting-the-status)
- [Commands List](#commands-list)
- [Example Commands](#example-commands)
  - [getCurrentlyUsedChannels](#example-command-getcurrentlyusedchannels)
  - [updateM3U](#example-command-updatem3u)
- [Notes](#notes)

---

## API (without authentication)
- **Requirement**: API must be enabled within the settings.  
- **Example API request with `curl`**:  

### Getting the Status:
For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"status"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"status\"}" http://localhost:34400/api/
```

---

## API (with authentication)
### Requirements:
- API must be enabled in the settings.
- Authentication must be enabled in the settings.
- The user must have the appropriate rights to perform API requests.

### Important:
- After every API request, a new token is generated.
- Tokens are valid for 60 minutes and can only be used once.
- Each API response contains a new token for the next request.

### Example API Request (with authentication)

#### Step 1: Login
**Request:**  
For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"login","username":"plex","password":"123"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"login\",\"username\":\"plex\",\"password\":\"123\"}" http://localhost:34400/api/
```

**Response:**  
```json
{
  "token": "U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv"
}
```

---

#### Step 2: Requesting the Status
**Request:**  
For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"status","token":"U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"status\",\"token\":\"U0T-NTSaigh-RlbkqERsHvUpgvaaY2dyRGuwIIvv\"}" http://localhost:34400/api/
```

**Response:**  
```json
{
  "systemInfo": {
    "appVersion": "1.8.0(29)",
    "apiVersion": "2.0.0",
    "epgSource": "XEPG",
    "systemURLs": {
      "dvr": "localhost:34400",
      "m3u": "http://localhost:34400/m3u/threadfin.m3u",
      "xepg": "http://localhost:34400/xmltv/threadfin.xml"
    },
    "channelInfo": {
      "activeChannels": 185,
      "allChannels": 2049,
      "xepgChannels": 46
    }
  },
  "token": "mXiG1NE1MrTXDtyh7PxRHK5z8iPI_LzxsQmY-LFn"
}
```

---

## Commands List:
The following commands can be used with the Threadfin API:
- `login`
- `status`
- `getCurrentlyUsedChannels`
- `updateM3U`
- `updateHDHR`
- `updateXMLTV`
- `updateXEPG`

---

## Example Commands

### Example Command: `getCurrentlyUsedChannels`

Use this command to display:
1. Active playlists.
2. Channels in the playlist being watched.
3. The number of active client connections per watched channel.

For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"getCurrentlyUsedChannels"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"getCurrentlyUsedChannels\"}" http://localhost:34400/api/
```

---

### Example Command: `updateM3U`

Use this command to refresh all M3U playlist data.

For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"updateM3U"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"updateM3U\"}" http://localhost:34400/api/
```

---

### Example Command: `updateHDHR`

Use this command to refresh all HDHomeRun tuners.

For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"updateHDHR"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"updateHDHR\"}" http://localhost:34400/api/
```

---

### Example Command: `updateXMLTV`

Use this command to refresh all XMLTV EPG data.

For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"updateXMLTV"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"updateXMLTV\"}" http://localhost:34400/api/
```

---

### Example Command: `updateXEPG`

Use this command to refresh all XEPG data.

For Unix/Linux/macOS:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"cmd":"updateXEPG"}' http://localhost:34400/api/
```

For Windows:
```cmd
curl -X POST -H "Content-Type: application/json" -d "{\"cmd\":\"updateXEPG\"}" http://localhost:34400/api/
```

---

## Notes:
- You can execute these commands from a different computer by replacing `localhost` with the Threadfin DVR’s IP address. Ensure your network is configured correctly to allow access.
- For authenticated commands, ensure you use the latest token from the previous API response.
```
