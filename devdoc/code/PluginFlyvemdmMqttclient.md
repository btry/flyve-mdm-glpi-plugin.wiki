PluginFlyvemdmMqttclient
===============






* Class name: PluginFlyvemdmMqttclient
* Namespace: 



Constants
----------


### MQTT_MAXIMUM_DURATION

    const MQTT_MAXIMUM_DURATION = 86400





Properties
----------


### $beginTimestamp

    protected integer $beginTimestamp





* Visibility: **protected**


### $mqtt

    protected \sskaje\mqtt\MQTT $mqtt





* Visibility: **protected**
* This property is **static**.


### $disconnect

    protected mixed $disconnect = false





* Visibility: **protected**


### $duration

    protected mixed $duration = self::MQTT_MAXIMUM_DURATION





* Visibility: **protected**


### $instance

    private \PluginFlyvemdmMqttclient $instance = null





* Visibility: **private**
* This property is **static**.


Methods
-------


### __construct

    mixed PluginFlyvemdmMqttclient::__construct()





* Visibility: **private**




### getInstance

    \PluginFlyvemdmMqttclient PluginFlyvemdmMqttclient::getInstance()

Get the unique instance of PluginFlyvemdmMqttclient



* Visibility: **public**
* This method is **static**.




### setHandler

    mixed PluginFlyvemdmMqttclient::setHandler($mqttHandler)





* Visibility: **public**


#### Arguments
* $mqttHandler **mixed**



### setKeepalive

    mixed PluginFlyvemdmMqttclient::setKeepalive($keepalive)





* Visibility: **public**


#### Arguments
* $keepalive **mixed**



### setMaxDuration

    mixed PluginFlyvemdmMqttclient::setMaxDuration($duration)





* Visibility: **public**


#### Arguments
* $duration **mixed**



### subscribe

    mixed PluginFlyvemdmMqttclient::subscribe($topic, \number $qos)

This method is used as a service running PHP-CLI only



* Visibility: **public**


#### Arguments
* $topic **mixed**
* $qos **number**



### publish

    true PluginFlyvemdmMqttclient::publish($topic, $message, \number $qos, \number $retain)





* Visibility: **public**


#### Arguments
* $topic **mixed**
* $message **mixed**
* $qos **number**
* $retain **number**



### pingresp

    mixed PluginFlyvemdmMqttclient::pingresp(\sskaje\mqtt\MQTT $mqtt, \sskaje\mqtt\Message\PINGRESP $pingresp_object)





* Visibility: **public**


#### Arguments
* $mqtt **sskaje\mqtt\MQTT**
* $pingresp_object **sskaje\mqtt\Message\PINGRESP**



### disconnect

    mixed PluginFlyvemdmMqttclient::disconnect()





* Visibility: **public**




### mustDisconnect

    mixed PluginFlyvemdmMqttclient::mustDisconnect()





* Visibility: **protected**




### sendTestMessage

    boolean PluginFlyvemdmMqttclient::sendTestMessage(\unknown $address, \unknown $port, $isTls, $sslCipher)

Send a test message to the MQTT broker



* Visibility: **public**


#### Arguments
* $address **unknown**
* $port **unknown**
* $isTls **mixed**
* $sslCipher **mixed**



### getMQTTConnection

    \sskaje\mqtt\MQTT|false PluginFlyvemdmMqttclient::getMQTTConnection()

get an instance of sskaje/mqtt/MQTT



* Visibility: **protected**




### buildMqtt

    mixed PluginFlyvemdmMqttclient::buildMqtt($socketAddress, $port, $isTls, $sslCipher)





* Visibility: **protected**


#### Arguments
* $socketAddress **mixed**
* $port **mixed**
* $isTls **mixed**
* $sslCipher **mixed**


