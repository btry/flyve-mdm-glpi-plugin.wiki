PluginFlyvemdmMqtthandler
===============






* Class name: PluginFlyvemdmMqtthandler
* Namespace: 
* Parent class: sskaje\mqtt\MessageHandler





Properties
----------


### $log

    protected \PluginFlyvemdmMqttlog $log





* Visibility: **protected**


### $startTime

    protected integer $startTime





* Visibility: **protected**


### $flyveManifestMissing

    protected mixed $flyveManifestMissing = true





* Visibility: **protected**


### $publishedVersion

    protected mixed $publishedVersion = null





* Visibility: **protected**


### $instance

    protected mixed $instance = null





* Visibility: **protected**
* This property is **static**.


Methods
-------


### __construct

    mixed PluginFlyvemdmMqtthandler::__construct()





* Visibility: **protected**




### getInstance

    mixed PluginFlyvemdmMqtthandler::getInstance()





* Visibility: **public**
* This method is **static**.




### publishManifest

    mixed PluginFlyvemdmMqtthandler::publishManifest($mqtt)





* Visibility: **protected**


#### Arguments
* $mqtt **mixed**



### pingresp

    mixed PluginFlyvemdmMqtthandler::pingresp(\sskaje\mqtt\MQTT $mqtt, \sskaje\mqtt\Message\PINGRESP $pingresp_object)

Handle MQTT Ping response



* Visibility: **public**


#### Arguments
* $mqtt **sskaje\mqtt\MQTT**
* $pingresp_object **sskaje\mqtt\Message\PINGRESP**



### publish

    mixed PluginFlyvemdmMqtthandler::publish(\sskaje\mqtt\MQTT $mqtt, \sskaje\mqtt\Message\PUBLISH $publish_object)

Handle MQTT publish messages



* Visibility: **public**


#### Arguments
* $mqtt **sskaje\mqtt\MQTT**
* $publish_object **sskaje\mqtt\Message\PUBLISH**



### updateAgentVersion

    mixed PluginFlyvemdmMqtthandler::updateAgentVersion(string $topic, string $message)

Update the version of an agent



* Visibility: **protected**


#### Arguments
* $topic **string**
* $message **string**



### publishFlyveManifest

    mixed PluginFlyvemdmMqtthandler::publishFlyveManifest()





* Visibility: **protected**




### updateInventory

    mixed PluginFlyvemdmMqtthandler::updateInventory($topic, $message)





* Visibility: **protected**


#### Arguments
* $topic **mixed**
* $message **mixed**



### updateLastContact

    mixed PluginFlyvemdmMqtthandler::updateLastContact($topic, $message)





* Visibility: **protected**


#### Arguments
* $topic **mixed**
* $message **mixed**



### deleteAgent

    mixed PluginFlyvemdmMqtthandler::deleteAgent($topic, $message)





* Visibility: **protected**


#### Arguments
* $topic **mixed**
* $message **mixed**



### saveInstallationFeedback

    mixed PluginFlyvemdmMqtthandler::saveInstallationFeedback($topic, $message)





* Visibility: **protected**


#### Arguments
* $topic **mixed**
* $message **mixed**



### saveGeolocationPosition

    mixed PluginFlyvemdmMqtthandler::saveGeolocationPosition($topic, $message)





* Visibility: **protected**


#### Arguments
* $topic **mixed**
* $message **mixed**


