# Enrollment process

## Enrollment requests

The guest user enrolls himself using a QR code sent by email, and containing useful data to build several HTTP requests.

The QR code contains:
- the URL of the backend for REST API requests
- a user token
- an invitation token

The URL of the backend is the base for requests builds by the client, which must be suffixed by the endpoint to reach. See the GLPI documentation to know more about the rest API of GLPI.
https://github.com/glpi-project/glpi/blob/master/apirest.md

The Flyve MDM plugin for GLPI provides new endpoints matching the itemtypes it provides for its own needs.

The user token is a token to authenticate against the REST API. When an administrator invites someone to enroll his devices, a account is created. The login is the email address provided by the administrator. The user token is unique among all user accounts. Using it alone is sufficient to get a session, as described in GLPI documentation.

The invitation token is a hash with limited lifetime to identify the invitation being used at enrollment time.

After the enollment the agent must connect to the MQTT broker. Credollmentthe serial of the device and the password sent by the backend in the enn

### Content in the QR code

- the Base URL to the Flyve MDM platform
- a User token for user authentifaction (required to get an acces to the API)
- an Invitation token to find which invitation to use

```json
{
  "url":"http://api.domain.com/",
  "user_token":"45erjbudklq5865sdkjhjks", 
  "invitation_token":"lkhjfkgsdf546634s"
}
```

### Obtaining a session token
The agent must first acquire a session token issuing a query like this:
```
GET http://api.domain.com/initSession?user_token=45erjbudklq5865sdkjhjks
Content-Type: application/json
```
Note: **the header is required**

Answer :
```
200 OK
{
   "session_token": "83af7e620c83a50a18d3eac2f6ed05a3ca0bea62"
}
```

### Check the current profile
The user may have access to his entity either by the registered profile, either by the guest profile, either both (if a registered user enrolls his own device).
To ensure the device always use the guest profile the device must run this query
```
GET http://api.domain.com/getFullSession?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```
Note: **the header is required**

Answer (truncated) : 
```
{
  "glpi_plugins": {
    "1": "flyvemdm",
    "2": "fusioninventory"
  },

( ... )

"glpiactiveprofile": {
    "id": 9,
    "name": "Flyve MDM guest users",
    ( ... )
  },

  ( ... )

  "plugin_flyvemdm_guest_profiles_id": 9
}
```

Many data are returned. The agent must read inside glpiactiveprofile the value **id**. This is the ID of the current profile. If it differs from the value of **plugin_flyvemdm_guest_profiles_id** then the device needs to change its profile. If they match, the device may skip the next request.

#### Switch to guest profile

```
GET http://api.domain.com/changeActiveProfile?profiles_id=9&session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```
Note: **the header is required**

Note the value **profiles_id** in the query string. The value must match **plugin_flyvemdm_guest_profiles_id** in the previous request

Answer : 
```
200 OK
```

### Instanciation of the agent
After a session token is acquired, the agent must create itself in the platform

```
POST http://api.domain.com/PluginFlyvemdmAgent?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```
Payload 
```
{"input":
  {
    "_email": "emailaddress@domain.com",
    "_invitation_token": "lkhjfkgsdf546634s",
    "_serial": "0123456ATDJ-045",
    "csr": "",
    "firstname": "my first name",
    "lastname": "my lastname"
    "version": "0.99.0"
  }
}
```

Note: csr is a certificate signing request : not fully implemented for now.

Answer if the enrollment fails, an JSON array is returned
400 Bad Request
```
[
  "ERROR_GLPI_ADD",
  "wrong email address"
]
```
The first string is a software error code.
The second string is an error message displayable to the user.

Answer if the enrollment succeeds
---------------------------------
200 OK
```
{
  "id": "17"
}
```

id is the ID if the agent in the database. It is needed for the next request.

### Get agent's initial settings (only if enrollment succeeded)

```
GET http://api.domain.com/PluginFlyvemdmAgent/17?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```

Answer if the request succeeds
200 OK
```
{
  "id": 65,
  "name": "user5@teclib.com",
  "version": "1.0.0",
  "computers_id": 65,
  "wipe": 0,
  "lock": 0,
  "enroll_status": "enrolled",
  "entities_id": 76,
  "plugin_flyvemdm_fleets_id": 103,
  "last_report": null,
  "last_contact": null,
  "certificate": "",
  "topic": "/76/agent/AZERTY",
  "mqttpasswd": "YTQUJagG7iBas45thrbwDxtzaQxZIhp4g",
  "api_token": "2qanibb1aoi16d7edqm6wcl14y6f3c24vtjupk4r"
  "broker": "demo.flyve.org",
  "port": 8883,
  "tls": 1,
  "android_bugcollecctor_url": "",
  "android_bugcollector_login": "",
  "android_bugcollector_passwd": "",
  "links": [
    {
      "rel": "Computer",
      "href": "https://demo.flyve.org/glpi/apirest.php/Computer/65"
    },
    {
      "rel": "Entity",
      "href": "https://demo.flyve.org/glpi/apirest.php/Entity/76"
    },
    {
      "rel": "PluginFlyvemdmFleet",
      "href": "https://demo.flyve.org/glpi/apirest.php/PluginFlyvemdmFleet/103"
    }
  ]
}
```
Note: the property certificate in the JSON payload is the certificate delivered to the agent if the client certificate feature is enabled.

**api_token**: to consume API from GLPI. Used to downlaod files and applications from HTTP(S).
**mqttpasswd**: password to access MQTT. Login is the serial of the device.

### Logout after enrollment

```
GET http://api.domain.com/killSession?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```

The answer should contain an empty body

Answer if the request succeeds

200 OK

Answer if the request fails

400 Bad Request

After logout, the session token provided in the invitation must be forgotten.
