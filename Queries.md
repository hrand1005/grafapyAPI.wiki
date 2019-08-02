A Query is how grafana gets a particular bit of data. A query object requires a host and an item to get a particular type of data, although groups and applications can be set to help filter what data you want to retrieve. 

# Query(host, item)

The constructor of your Query object. The constructor _requires_ a host and an item, and it supports some optional arguments.

|Parameters/Defaults|Description|
|---|---|
|host|The name of a host as configured in zabbix.|
|item|The name of an item as configured in zabbix. The item must be enabled and belong to the host in order for the Query to return data in grafana.|
|group<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_group="/.*/"_|A string group to which your host belongs (as configured in zabbix)|
|application<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_application=None_|A string application to which your item belongs (as configured in zabbix)|
|mode<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_mode=None_|Integer corresponding to the type of data displayed in your Query. Defaults to metric queries. <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_mode=0 for metric queries<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mode=2 for text queries_|
|alias<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_alias=None_|An optionally set name for your data. Note that certain panel operations require aliases, such as the [MathStatPanel](https://github.com/hrand1005/grafapyAPI/wiki/Panels#mathstatpanels).|

## Query example

Creating a query is quite simple. Simply provide a host and an item as you have them configured in zabbix:
```python
host = "Machine 1"
item = "Processor load (1 min average per core)"
q = Query(host, item, group="All Machines", application="CPU", alias="myQuery")
```

# Getters

Query's methods are simply getters for each of it's data members. May return 'None'.

## getAlias()

Returns this Query's alias.

## getApplication()

Returns this Query's application. 

## getGroup()

Returns this Query's group.

## getHost()

Returns this Query's host.

## getItem()

Returns this Query's item.

## getMode()

Returns this Query's mode.