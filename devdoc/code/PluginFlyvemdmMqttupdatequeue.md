PluginFlyvemdmMqttupdatequeue
===============






* Class name: PluginFlyvemdmMqttupdatequeue
* Namespace: 
* Parent class: CommonDBTM





Properties
----------


### $delay

    protected mixed $delay = 'PT30S'





* Visibility: **protected**
* This property is **static**.


Methods
-------


### prepareInputForAdd

    mixed PluginFlyvemdmMqttupdatequeue::prepareInputForAdd($input)





* Visibility: **public**


#### Arguments
* $input **mixed**



### setDelay

    mixed PluginFlyvemdmMqttupdatequeue::setDelay($delay)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $delay **mixed**



### getTypeName

    mixed PluginFlyvemdmMqttupdatequeue::getTypeName($count)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $count **mixed**



### cronInfo

    array PluginFlyvemdmMqttupdatequeue::cronInfo($name)

get Cron description parameter for this class



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **mixed** - &lt;p&gt;string name of the task&lt;/p&gt;



### cronUpdateTopics

    \interger PluginFlyvemdmMqttupdatequeue::cronUpdateTopics($task)

Update MQTT topics in the update queue



* Visibility: **public**
* This method is **static**.


#### Arguments
* $task **mixed** - &lt;p&gt;Object of CronTask class for log / stat&lt;/p&gt;


