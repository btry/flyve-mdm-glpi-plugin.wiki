PluginFlyvemdmEntityconfig
===============






* Class name: PluginFlyvemdmEntityconfig
* Namespace: 
* Parent class: CommonDBTM



Constants
----------


### RIGHT_FLYVEMDM_DEVICE_COUNT_LIMIT

    const RIGHT_FLYVEMDM_DEVICE_COUNT_LIMIT = 128





### RIGHT_FLYVEMDM_APP_DOWNLOAD_URL

    const RIGHT_FLYVEMDM_APP_DOWNLOAD_URL = 256





### RIGHT_FLYVEMDM_INVITATION_TOKEN_LIFE

    const RIGHT_FLYVEMDM_INVITATION_TOKEN_LIFE = 512





### CONFIG_DEFINED

    const CONFIG_DEFINED = -3





### CONFIG_PARENT

    const CONFIG_PARENT = -2





Properties
----------


### $dohistory

    public boolean $dohistory = true





* Visibility: **public**


### $rightname

    public mixed $rightname = 'flyvemdm:entity'





* Visibility: **public**
* This property is **static**.


Methods
-------


### getTypeName

    mixed PluginFlyvemdmEntityconfig::getTypeName($nb)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $nb **mixed**



### canUpdate

    Boolean PluginFlyvemdmEntityconfig::canUpdate()





* Visibility: **public**
* This method is **static**.




### post_getFromDB

    mixed PluginFlyvemdmEntityconfig::post_getFromDB()





* Visibility: **public**




### prepareInputForAdd

    mixed PluginFlyvemdmEntityconfig::prepareInputForAdd($input)





* Visibility: **public**


#### Arguments
* $input **mixed**



### prepareInputForUpdate

    mixed PluginFlyvemdmEntityconfig::prepareInputForUpdate($input)





* Visibility: **public**


#### Arguments
* $input **mixed**



### sanitizeTokenLifeTime

    mixed PluginFlyvemdmEntityconfig::sanitizeTokenLifeTime($input)





* Visibility: **protected**


#### Arguments
* $input **mixed**



### hook_entity_add

    mixed PluginFlyvemdmEntityconfig::hook_entity_add(\CommonDBTM $item)

create folders and initial setup of the entity related to MDM



* Visibility: **public**


#### Arguments
* $item **CommonDBTM**



### hook_entity_purge

    mixed PluginFlyvemdmEntityconfig::hook_entity_purge(\CommonDBTM $item)

Cleanup MDM related data for the entity being deleted



* Visibility: **public**


#### Arguments
* $item **CommonDBTM**



### setEnrollToken

    mixed PluginFlyvemdmEntityconfig::setEnrollToken()

Generate a displayable token for enrollment



* Visibility: **protected**




### getFromDBOrCreate

    mixed PluginFlyvemdmEntityconfig::getFromDBOrCreate($ID)





* Visibility: **public**


#### Arguments
* $ID **mixed**



### getTabNameForItem

    mixed PluginFlyvemdmEntityconfig::getTabNameForItem(\CommonGLPI $item, $withtemplate)





* Visibility: **public**


#### Arguments
* $item **CommonGLPI**
* $withtemplate **mixed**



### getUsedConfig

    mixed PluginFlyvemdmEntityconfig::getUsedConfig($fieldref, $entities_id, $fieldval, $default_value)

Retrieve data of current entity or parent entity



* Visibility: **public**
* This method is **static**.


#### Arguments
* $fieldref **mixed** - &lt;p&gt;string   name of the referent field to know if we look at parent entity&lt;/p&gt;
* $entities_id **mixed**
* $fieldval **mixed** - &lt;p&gt;string   name of the field that we want value (default &#039;&#039;)&lt;/p&gt;
* $default_value **mixed** - &lt;p&gt;value to return (default -2)&lt;/p&gt;



### displayTabContentForItem

    mixed PluginFlyvemdmEntityconfig::displayTabContentForItem(\CommonGLPI $item, $tabnum, $withtemplate)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $item **CommonGLPI**
* $tabnum **mixed**
* $withtemplate **mixed**



### isNewID

    boolean PluginFlyvemdmEntityconfig::isNewID(integer $ID)

is the parameter ID must be considered as new one ?



* Visibility: **public**
* This method is **static**.


#### Arguments
* $ID **integer** - &lt;p&gt;ID of the item (-1 if new item)&lt;/p&gt;



### showFormForEntity

    mixed PluginFlyvemdmEntityconfig::showFormForEntity(\Entity $item)





* Visibility: **public**


#### Arguments
* $item **Entity**



### getSearchOptions

    mixed PluginFlyvemdmEntityconfig::getSearchOptions()





* Visibility: **public**



