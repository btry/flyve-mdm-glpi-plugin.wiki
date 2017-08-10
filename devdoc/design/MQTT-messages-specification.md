# Introduction

MQTT messages are JSON strings

# MQTT Topic hierarchy

```
/
+- <FlyvemdmManifest>
|  +- Status
|  |   +- Version
|
+- <1st entity-ID>
|  +- agent
|  |  +- <1st Device's serial>
|  |  |  +- Command/Subscribe
|  |  |  +- Command/Ping
|  |  |  +- Command/Geolocate
|  |  |  +- Command/Lock
|  |  |  +- Command/Wipe
|  |  |  +- Command/Inventory
|  |  |  +- Command/Unenroll
|  |  | 
|  |  |  +- Status/Ping
|  |  |  +- Status/Geolocation
|  |  |  +- Status/Inventory
|  |  |  +- Status/Install
|  |  |  +- Status/Unenroll
|  |  |  +- Status/Task
|  |  |  +- Status/Online
|  |  |  
|  |  +- <2nd Device's serial ...>
|  |  +- <Nth Device's serial >
|  |
|  +- fleet
|     +- <1st fleet ID>
|     |  +- <1st PolicyGroup>
|     |  +- <2nd PolicyGroup...>
|     |  +- <nth PolicyGroup>
|     |   
|     +- <2nd fleet ID ...>
|     +- <Nth fleet ID>
|  
+- <2nd Entity-ID...>
+- <Nth entity-ID>
```

# MQTT messages sent by the plugin

## Subscription to topics after assignation of a device to a fleet

The database model makes a device is assigned to one and only one fleet. However the JSON format in the message allows a possible removal of this contraint in the future.

Sub topic ```/Command/Subscription```

```
{
    "subscribe" : [
        {"topic": "topic_1"},
        {"topic": "topic_2"},
        {"topic": "topic_3"}
    ]
}
```

QoS of the message = 1

## Wipe command

Sub topic ```/Command/Wipe```

```json
{
    "wipe" : "now"
}
```

QoS of the message = 2


## Ping query


Sub topic ```Command/Ping```

```json
{
    "query" : "Ping"
}
```

Expected answer

Sub topic ```Status/Ping```
``` ! ```

## Geolocation query


Sub topic ```Command/Geolocate```

```json
{
    "query" : "Geolocate"
}
 ```

Expected answer

Sub topic ```Status/Geolocation```
```  {"latitude":48.1054276,"longitude":-1.67820699,"datetime":1476345332}  ```


## Unenroll query

Sub topic ```Command/Unenroll```

```json
 {
    "unenroll": "Now"
}
 ```

Expected answer

Subtopic ```Status/Unenroll```

```{"unenroll": "unenrolled"}```

## MQTT message for policy deployment

There are many policies available. Some may be applied, some not.

When the backend needs to notify a fleet or an agent about new policy settings, the backends send all policies actually applied, in a single message. 

Example :
```json
{
    "policies": [
        { "passwordQuality" : "PASSWORD_QUALITY_ALPHABETIC", "taskId": "1"},
        { "passwordMinLowerCase" : "6", "taskId": "3"},
        { "passwordMinUpperCase" : "2", "taskId": "4"},
        { "MaximumFailedPasswordsForWipe" : "6", "taskId": "9"}
    ],
    "encryption": [
         { "setEncryption" : "true", "taskId": "11"}
    ]
}
```

### Password settings policies

Policies are sent to the subtopic ```Command/<PolicyGroup>```. PolicyGroup is meant to group in a single MQTT message all policies which belong to this group. If a single policy of the group must be updated, all other policies of the same group will be updated too, no matter their value did not change. If some policies in the group are not set for a fleet they will b e sent with a default value and without a taskId

```json
{
    "policies": [
        { "passwordEnabled": "true|false", "taskId": "2"},
        { "passwordQuality" : "PASSWORD_QUALITY_NUMERIC|PASSWORD_QUALITY_ALPHABETIC|PASSWORD_QUALITY_ALPHANUMERIC|PASSWORD_QUALITY_COMPLEX|PASSWORD_QUALITY_SOMETHING|PASSWORD_QUALITY_UNSPECIFIED", "taskId": "3"},
        { "passwordMinLetters" : "0|1|2|..", "taskId": "4"},
        { "passwordMinLowerCase" : "0|1|2|..", "taskId": "5"},
        { "passwordMinUpperCase" : "0|1|2|..", "taskId": "6"},
        { "passwordMinNonLetter" : "0|1|2|..", "taskId": "7"},
        { "passwordMinNumeric" : "0|1|2|..", "taskId": "7"},
        { "passwordMinLength" : "0|1|2|..", "taskId": "8"},
        { "MaximumFailedPasswordsForWipe" : "0|1|2|..", "taskId": "9"},
        { "MaximumTimeToLock" : "time in MS", "taskId": "10"},
        { "passwordMinSymbols" : "0|1|2|..", "taskId": "11"}
    ]
}
```

Below is an actual example of policies for password settings
```json
{
    "policies": [
        { "passwordEnabled": "true", "taskId": "2"},
        { "passwordQuality" : "PASSWORD_QUALITY_COMPLEX", "taskId": "3"},
        { "passwordMinLetters" : "4", "taskId": "4"},
        { "passwordMinLowerCase" : "2", "taskId": "5"},
        { "passwordMinUpperCase" : "2", "taskId": "6"},
        { "passwordMinNonLetter" : "1", "taskId": "7"},
        { "passwordMinNumeric" : "1", "taskId": "7"},
        { "passwordMinLength" : "8", "taskId": "8"},
        { "MaximumFailedPasswordsForWipe" : "5", "taskId": "9"},
        { "MaximumTimeToLock" : "5000", "taskId": "10"},
        { "passwordMinSymbols" : "0"}
    ]
}
```

### Application deployment policies

There are two application deployment policies. One policy actually deploys an application, the other one removes an application. These policies may both apply multiple times on the same fleet target. 

The deployment policy retains a remove_on_delete flag. If this flag is set, removal of the deployment policy will create a policy in charge of the deletion of the same application, applied to the same fleet target.

Deployment and removal of application may share the samme MQTT message.

#### Example 

##### Three deployment policies are applied to a single fleet target

```json
{
    "application" : [
        {"deployApp" : "org.fdroid.fdroid", "id" : "1", "version": "18", "taskId": "11"},
        {"deployApp" : "com.domain.application", "id" : "42", "version": "2", "taskId": "14"},
        {"deployApp" : "com.domain.application", "id" : "5", "version": "42", "taskId": "19"}
    ]
}
```
### When the application deployment message is sent

The status of the task is set to  ```sent```

### When the device receives a application deployment policy

The agent sends the following MQTT message to its topic ```<serial>/Status/Install```:
```json
{
    "ack": [
        {"name": "org.fdroid.fdroid"},
        {"name": "com.domain.application"}
    ]
}
```

The status of the task is set to ```received```

##### One application removal policies is applied to a fleet target

```json
{
    "application" : [
        {
           "removeApp" : "org.fdroid.fdroid", 
           "taskId": "16"
        }
    ]
}
```

##### Deployemnt and removal of applications might share the same message

```json
{
   "application": [
      {
         "deployApp": "org.fdroid.fdroid", 
         "id": "1", 
         "version": "18", 
         "taskId": "8"
      },
      { 
         "deployApp": "com.domain.application", 
         "id": "42", 
         "version": "2", 
         "taskId": "25"
      },
      {
         "removeApp": "org.removeme.app",
         "taskId": "24"
      }
   ]
}
```

### File deployment policies

#### Example of file deployment policy

```json
{
   "file": [
      {
         "deployFile": "%SDCARD%/path/to/file.ext",
         "id": "8",
         "version": "18",
         "taskId": "23"
      }
   ]
}
```

#### Example of file removal policy

```json
{
   "file": [
      {
         "removeFile": "%SDCARD%/path/to/file.ext",
         "taskId": "24"
      }
   ]
}
```

### Peripheral related policies

```json
{
    "camera": [
        { "disableCamera" : "true|false", "taskId": "25"}
    ]
}
```

### Device access policies

```json
{
    "lock": [
        { "locknow" : "true|false", "taskId": "28"}
    ]
}
```

```
{
    "encryption": [
        { "storageEncryption" : "true|false", "taskId": "27"}
    ]
}
```

### Connectivity policies


3 policies are available, a registered user can choose to apply only some of them. This means the array in the JSON may contain a subset of the JSON array below.

```json
{
    "connectivity": [
        { "disableWifi" : "true|false"}
        { "disableGPS" : "true|false"}
        { "disableBluetooth" : "true|false"}
    ]
}
```
## (Uhuru Mobile) Applications available from the launcher

```json
{
    "launcher": 
        { "code" : "update|start|unlock",
          "data" : [
            {"name" : "com.android.contacts"},
            {"name" : "com.android.mms"},
            {"name" : "com.android.settings"}
        ]}
}
```
### Property :
- **code** : identifiant de commande
        _start_ : lance l'application launcher
        _update_ : met à jour l'application launcher
        _unlock_ : déverouille le 'screen pinning'
- **data** : liste des applications
        _name_ : package de l'application à autoriser sur le terminal

Ps1: Dans le cas où une seule application est référencée, celle-ci est exécutée automatiquement (autolaunch).
Ps2: Dans le cas d'une liste d'applications, celles_ci sont affichées sur un bureau.

# MQTT messages sent by a device

## FlyveMDM version manifest

This subtopic contains metadata about Flyve MDM published to each device. This is the current version of the backend.

Sub topic ```/FlyvemdmManifest/Status/Version```

```json
{
    "version":"0.6.0"
}
```

## Task status

This subtopic is used by agents to feedback the progress of a policy deployment. The message may contain several statuses as described below. This is not mandatory. 

Sub topic ```/Status/Task```

```json
{
    "updateStatus": [
        {"taskId": "12", "status": "in progress"},
        {"taskId": "14", "status": "download"},
        {"taskId": "15", "status": "done"},
    ]
}
```

The status value may be any string up to 255 chars except the reserved statuses (see below). The status should be a short string. In the future, statuses will be mormalized.

Reserved statuses:
* queued


# Sources

Spec MQTT  3.1.1 : http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/csprd01/mqtt-v3.1.1-csprd01.html#_Toc376954407